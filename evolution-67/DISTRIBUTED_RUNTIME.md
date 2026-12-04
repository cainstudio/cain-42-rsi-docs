# Distributed Runtime

Implementation: `worker_daemon.py`, `fleet.py`. Tests: `test_real_worker_*`, `test_fleet_*`, `test_bwrap_*`.

## Worker process

Each worker is `python -m cain.aos.worker_daemon` with:

- a signed child grant file (0600) containing mission, worker id, parent, capabilities, side effects, op
  budget, expiry and signature;
- the authority public key;
- a private workspace;
- an environment with only `PATH`, `PYTHONPATH`, `PYTHONDONTWRITEBYTECODE`, `HOME`.

No journal path, memory DB, keyring or provider credential is passed.

## Protocol

JSON lines over stdin/stdout:

```
parent → worker: task {task_id, operation, parameters, capability, side_effect, operation_digest}
                 cancel {task_id} · shutdown · ping
worker → parent: REGISTER {pid, capabilities, ...} · HEARTBEAT · ACCEPTED · RESULT {sha256, output_digest}
                 ERROR {code} · CANCELLED · PONG
```

The worker verifies the grant signature, mission, expiry, capability, side effect and operation budget, and
refuses a repeated operation digest. The parent independently authorizes through `ChildAuthority` before sending.

## Fleet controller

- `spawn` writes the grant, starts the process (optionally inside bwrap), waits for REGISTER, records a pid.
- `submit` authorizes, sends the task, waits for ACCEPTED then RESULT, hashes the artifact.
- `heartbeat_ok`, `stats`, `cancel`, `restart`, `kill`, `shutdown`, `scale`.
- Bound: `max_workers`; dead handles can be replaced with the same id.
- Natural scale test: 1 → 100 processes (see `FLEET_SCALING.md`).

## What is genuinely distributed

- Separate OS processes with distinct pids.
- Separate workspaces.
- Parent-side and worker-side authorization.
- Process death is real; restart is a new process.

## What is not

- No network transport (pipes only); workers are launchable only by the parent on the same host.
- No distributed queue across hosts.
- No process-per-worker OS user.
- `bwrap` mode is namespace isolation, not a VM.
