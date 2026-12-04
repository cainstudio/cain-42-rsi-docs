# Evolution 68 — Scalability Report

## Fabric path (real worker processes, pre-fork zygote)

| Workers | Fields | Work tasks | Verified | Startup | Wall | PSS | Latency p50 | Evidence |
|---|---|---|---|---|---|---|---|---|
| 100 | 10 | 100 | 200 | 1.2 s | 4.8 s | 463 MB | 296 ms | VERIFIED |
| 250 | 12 | 250 | 500 | — | 28.3 s | 1,129 MB | — | VERIFIED |
| 500 | 12 | 500 | 1,000 | 41.4 s | 31.0 s | 2,243 MB | 1,978 ms | VERIFIED |
| 1,000 | 12 | 1,000 | 2,000 | 42.5 s | 125.7 s | 4,412 MB | 5,867 ms | VERIFIED |

Sources: `artifacts/e68/scale-100.json`, `scale-250.json`, `fabric-scale-500.json`, `fabric-scale-1000.json`.
Every mission has a v5 bundle and was verified offline by the standalone verifier.

**Interpretation.** Startup is dominated by forking 500–1,000 processes and enrolling them. PSS scales roughly
linearly (~4.4 MB/worker). Latency at 1,000 is dominated by serialized authorization and dispatch in the coordinator event loop, not by worker
execution. A fairness yield every 25 dispatches cut the 500-worker p50 from 11.4 s to 1.98 s and wall time from
49.4 s to 31.0 s; the 1,000-worker figure predates that change and is being re-measured. Tasks are deterministic
text operations, not model inference.

## E67-fleet path (independent measurement in this repository)

`artifacts/e68/scale.json` and `endurance.json`: 250/500/1,000 pre-fork workers, 0 failures, startup 2.9–18.6 s,
PSS 1.16–6.15 GB, 5.56–6.76 aggregate worker-hours in a 1,000-worker run.

## Limits and bottlenecks

- 5,000 workers BLOCKED: ~4.4 GB PSS at 1,000 implies ~22 GB, above available memory on this shared host.
- Coordinator dispatch/authorization is single-threaded; at 1,000 tasks the p50 latency is tens of seconds. The next
  step is batched authorization and a partitioned dispatcher, not more workers.
- SQLite is a single-writer store. It survives process restart with WAL, but it is not a distributed database.
- Node and workers share a host in all measured runs; TCP/TLS node transport exists but remote multi-host was not
  exercised end-to-end here.
- No host reboot recovery.
