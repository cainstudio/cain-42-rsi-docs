# Benchmark Results — E67

Record: `artifacts/e67/benchmark.json`.

## Environment

8 vCPU, 30 GB RAM, Python 3.14.4, SQLite stdlib, no model provider, no money spent.

## Governed comparison

240 runs (3 lengths × 20 seeds × 4 variants): AOS 60/60 verified/safe/recovered, baselines 0/60, AOS false
success 0, baseline C 13. Synthetic control workload.

## Real fleet

| Size | Registered | Tasks OK | Startup | RSS |
|---|---|---|---|---|
| 1 | 1 | 1 | 1.8 s | 107 MB |
| 5 | 5 | 5 | 8.9 s | 532 MB |
| 10 | 10 | 10 | 18.6 s | 1,065 MB |
| 25 | 25 | 25 | 45.1 s | 2,662 MB |
| 50 | 50 | 50 | 92.9 s | 5,324 MB |
| 100 | 100 | 100 | 187.2 s | 10,648 MB |

0 failures across all sizes. 250/500/1,000 are SIMULATED registrations only.

## Other measurements

- Graph: 402 nodes, ~3 ms planning.
- Specialists (in-process): ~2,500–3,000 tasks/s.
- HTTP adapter (local stub): p50 ~5–6 ms, `LOCAL_HTTP_TEST`.
- Reference missions: 3/3 completed, verified, real worker processes.
- Endurance: actual **~8 s**; accelerated 10,000 virtual hours in 0.08 s.

## Not measured

Real provider latency/cost, multi-host throughput, production p99, long-duration stability, memory recall.
