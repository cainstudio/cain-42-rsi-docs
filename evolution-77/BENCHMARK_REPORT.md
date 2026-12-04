# Evolution 77 — Benchmark Report

| Benchmark | Result | Mode |
|---|---|---|
| A. 1,000,000 durable task rows | PASS | LOCAL MEASURED REAL INSERTS |
| B. 250-task DAG scheduling | 54.59 tasks/s | SEQUENTIAL WAVES |
| C. 8-thread concurrency | 100/100 verified, 70.44 tasks/s | REAL ENGINE CALLS |
| D. Agent records | 1/10/100/1,000 records | CONTROL PLANE, NOT PROCESSES |
| E. SIGKILL recovery | 0 duplicates | REAL SUBPROCESS |
| F. Mission completion | 250/250 | INDEPENDENT RE-EXECUTION |
| G. Peak RSS | 348.61 MB | LOCAL |
| H. Cost | $0.00118976 estimated host cost | ASSUMED $0.05/h, NOT A BILL |
| I. Public memory benchmarks | NOT RUN | BLOCKED |
| J. Adversarial suite | 80/80 scenario records blocked | SAME-PROJECT LAB |

## Latency (8 concurrent threads)
- p50: **32.747 ms**
- p95: **293.993 ms**
- p99: **578.679 ms**

The slower concurrent tail is expected from SQLite's single-writer serialization. This is a
single-host benchmark, not a production capacity guarantee.
