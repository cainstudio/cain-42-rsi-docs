# Performance (simulation, one host)

_Generated from `artifacts/evolution-59/report.json` (2026-11-13T02:13:16Z, git d9964f80d6, host vultr, Python 3.14.4, MuJoCo 4.0.1, asyncua 2.1.0)._

**The MuJoCo/OPC-UA lab is SIMULATION: no hardware was connected or actuated. The permit service is a separate LIVE deployment on the public gateway (real Ed25519 permits, SQLite state, revocation, offline verification); PX4 is SITL (software-in-the-loop), not an aircraft.**

Reproduce: `python3 scripts/evolution59/run.py      # interpreter needs mujoco, asyncua, cryptography`

| measurement | n | p50_ms | p95_ms | p99_ms | max_ms | note |
|---|---|---|---|---|---|---|
| cain_permit_issue | 30 | 3.917 | 6.93 | 9.699 | 9.699 |  |
| estop_latency | 10 | 19.634 | 27.236 | 27.236 | 27.236 | safety controller polls at 50 Hz; wall-clock stamps in one host; SIMULATED |
| gateway_validate_and_dispatch | 30 | 11.467 | 20.543 | 21.314 | 21.314 |  |

Localhost TCP between processes; MuJoCo stepped in real time at 500 Hz; safety polling 50 Hz; sequential client.
These numbers describe this simulation on this host only.


## Live service benchmark (2026-11-13T02:18:33Z)

same host, direct to gateway :8088 (no Traefik hop). One host, sequential, **no concurrent-load result is claimed** (the load test was stopped after the
host's gateway watchdog restarted both instances). Errors: 0. Sequential throughput:
2.31 full cycles/s (each cycle = 2 observations + fuse + permit + consume +
evidence). Artifact: `artifacts/evolution-59/live/live_bench.json`.

| measurement | n | p50_ms | p95_ms | p99_ms | max_ms |
|---|---|---|---|---|---|
| observation | 30 | 31.76 | 306.04 | 358.83 | 358.83 |
| world_fuse | 15 | 35.4 | 101.32 | 102.0 | 102.0 |
| permit_issue | 15 | 47.6 | 177.02 | 327.43 | 327.43 |
| permit_consume | 15 | 31.48 | 139.92 | 177.71 | 177.71 |
| evidence_export | 15 | 73.41 | 99.23 | 213.78 | 213.78 |

These are HTTP round trips through the full gateway, not in-process kernel timings. Latency varies with host load;
the numbers are committed with the run, not remembered.
