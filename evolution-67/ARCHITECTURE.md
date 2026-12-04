# Architecture — E67

## New components

| Component | Role |
|---|---|
| `cain/aos/worker_daemon.py` | independently launched worker process; JSON-line protocol; verifies signed grant; allowlisted operations |
| `cain/aos/worker_tasks.py` | deterministic operations (hash, scan, CSV stats, diff, write, probe) |
| `cain/aos/fleet.py` | spawns/controls real worker OS processes, submits tasks, heartbeats, restart, bounds |
| `cain/aos/reference_missions67.py` | three real reference missions with worker processes, verification and v4 evidence |
| `cain/aos/evidence67.py` | bundle v4 |
| `cain/aos/check67.py` | 32 invariants |
| `cain/aos/lab67.py` | 151 scenarios |
| `cain/aos/benchmark67.py` | fleet scaling + missions + endurance + comparison |
| `scripts/evolution67/verify_e67_offline.py` | standalone verifier |

Changed: `providers.py` (request ids, records, capabilities, discovery, health), `clawx.py` (fleet/worker/provider
events), `clawx-site/missions.*` (fleet panel), verifier compatibility for v4.

## Execution

```
contract → graph/plan → child grant → fleet.spawn (OS process)
        → task message (capability, operation, digest)
        → parent ChildAuthority ALLOW → worker grant re-check → allowlisted operation
        → artifact written in worker workspace → parent hashes/records
        → independent verifier → ClawX event → v4 bundle → offline verifier
```

## Trust boundaries

Parent holds authority key, journal, memory and (if configured) provider credentials. Worker gets a signed
grant, the authority public key, a private workspace and a clean environment. `bwrap` mode adds mount/network
isolation. The parent never sends API keys to workers.

## Safety defaults

Fleet bound; supervisor off; provider router refuses without config; production missions require the E62 gate;
ClawX API off without tokens; no deployment.
