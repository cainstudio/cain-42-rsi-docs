# Governed Agent Environments

## What the runtime actually isolates

The reference runtime gives each mission:

- a filesystem workspace directory (`workspace/`) where artifacts are written as `<mission>.<step>.json`;
- a separate SQLite journal file and memory file under the mission root;
- a process boundary only to the extent the host provides one. The runtime runs in-process.

It does **not** provide:

- a container, namespace, cgroup, seccomp profile or network egress rule;
- secret injection or temporary credentials;
- snapshots of the workspace before a step (it records a SHA-256, not a restore point);
- OS-level prevention of a capability engine reading the host filesystem.

Any engine called by `CapabilityRunner` runs in the same Python process with the same permissions as the
runtime. A malicious engine package could read `/etc/passwd`, open a socket, or delete files. This is a real
limitation and is why the runtime is labelled a reference implementation, not a sandbox.

## What exists elsewhere in the repository

The repository has OS-level work that this evolution does not re-implement and does not claim to have tested
here:

- `cain/isolation/` (sandbox fabric, provenance chain) — E60-era substrate.
- `cain/argus/physical.py` — explicitly SIMULATED.
- `deploy/helm/mcpgate-boundary` — Kubernetes appliance manifests.
- `cain_ebpf`, `cain_plugin_sentinel.bpf.c` — eBPF prototypes.

Linking AOS to those is Evolution 64 work. Until it is done, do not say AOS "sandboxes" an agent.

## Recommended execution model

For consequential missions:

1. run the runtime inside a disposable container with a read-only root filesystem and a writable workspace mount;
2. no network egress except an allowlisted proxy;
3. inject short-lived credentials via the environment, never a long-lived key file;
4. mount the engine packages read-only;
5. use the E62 boundary for the tool call, so the permit check happens in the container that performs the effect;
6. keep the journal and evidence bundle outside the container or on a volume the agent cannot write after the run.

None of steps 1–6 is executed by this evolution's tests.

## Can a logical CAIN policy stop an OS-level bypass?

No. If an agent can call `subprocess.run` or open a socket directly, a Python-level policy cannot prevent it.
The claim the code supports is narrower and true: **the governed path** requires a decision and a permit;
**an ungoverned path that the agent can reach** is not prevented by this module. E62's `PermitGuard` is the
mechanism that makes the handler refuse a request without a permit, and it only works if the handler is the
only way to perform the effect.

## Test coverage

No sandbox escape tests are included because there is no sandbox. Lab A32 tests a compromised engine that
raises: the runtime records `FAILED` and writes no artifact. That is failure containment at the record level,
not process isolation.
