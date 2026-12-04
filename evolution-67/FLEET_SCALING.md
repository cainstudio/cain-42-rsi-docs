# Fleet Scaling

Implementation: `cain/aos/fleet.py`, `cain/aos/benchmark67.py`. Evidence: `artifacts/e67/benchmark.json`.

## Real process results (2026-11-13, 8 vCPU / 30 GB host)

| Requested | Registered | Tasks OK | Startup | Work | RSS |
|---|---|---|---|---|---|
| 1 | 1 | 1 | 1.8 s | 0.005 s | 107 MB |
| 5 | 5 | 5 | 8.9 s | 0.029 s | 532 MB |
| 10 | 10 | 10 | 18.6 s | 0.056 s | 1,065 MB |
| 25 | 25 | 25 | 45.1 s | 0.163 s | 2,662 MB |
| 50 | 50 | 50 | 92.9 s | 0.263 s | 5,324 MB |
| **100** | **100** | **100** | 187.2 s | 0.597 s | **10,648 MB** |

All 100 processes registered, each executed a task, 0 failures. No simulated row is counted as real.

## Simulated registrations

250 / 500 / 1,000 workers exist only as in-memory registration records (`mode: SIMULATED`, 0 processes).
2,000 / 5,000 were not attempted.

## Why 250+ is blocked

RSS per worker ~106 MB (sum of per-process RSS, includes shared pages). 250 × ~106 MB ≈ 26 GB, beyond the
~15 GB available while production services run. A real 250-worker test needs a larger host or a lower-footprint
worker (fewer imports, pre-fork, shared memory). Claiming 250+ here would be false.

## Hard bounds

`DistributedFleet.max_workers`; spawn raises beyond it. Workers cannot spawn workers (no fleet API in the
worker daemon). No recursive delegation.

## Measured throughput caveat

`tasks/s` is parent-side dispatch + allowlisted local computation, not model inference. It is 150–210 tasks/s at
these sizes, dominated by protocol and authorization, not by CPU.
