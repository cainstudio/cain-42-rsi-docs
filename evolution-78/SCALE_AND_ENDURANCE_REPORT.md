# Evolution 78 — Scale and Endurance Report

## Organizations and concurrency

| Configuration | Verified tasks | Throughput | Speedup vs 1 |
|---:|---:|---:|---:|
| 1 thread | 32/32 | 56.73 tasks/s | 1.00x |
| 2 threads | 32/32 | 74.90 tasks/s | 1.32x |
| 4 threads | 32/32 | 83.91 tasks/s | 1.48x |
| 8 threads | 32/32 | 77.42 tasks/s | 1.36x |
| 16 threads | 32/32 | 71.73 tasks/s | 1.26x |

The best configuration was four threads, not sixteen. This is a throughput measurement on one host,
not evidence that more agents are more intelligent. 49 signed specialist records are **not** 49
concurrent processes.

## 1-hour actual elapsed campaign

- Status: **COMPLETED**
- UTC start: `2026-11-15T00:22:36.958182+00:00`
- UTC end: `2026-11-15T01:22:37.001153+00:00`
- Actual elapsed: **3,600.043 s**
- Cycles: **3,578**
- Tasks executed: **3,578**
- Independently verified: **3,578**
- Failures: **0**
- Verification rate: **1.0**
- Checkpoints: **59**, hash chain valid
- Clock: **ACTUAL_WALL_CLOCK**
- Execution: real Agentic75 engines with a distinct verifier identity re-execution

This is one real hour, not a virtual clock. It does **not** establish 6/24/72/168-hour endurance.

## Distributed execution

- Real remote task on `45.76.169.191` (`vultr`): PASS
- Remote result signature verified: PASS
- Replay attempt refused: PASS
- Induced blackhole partition: blocked, not accepted, recovered, route removed
- Trust scope: TOFU / same administrative domain
- Independent witness: **none**
- Multi-host mission: **not tested**

## Not tested

- 1,000 actual concurrent agents.
- 6/24/72/168-hour campaigns.
- Multi-region mission scheduling.
- Hardware-isolated sandbox.
