# Performance benchmarks

_Generated 2026-11-13T02:59:55Z from the implementation in this repository. Tests: `python3 -m pytest -q tests/test_evolution60_commit.py tests/test_evolution60_live.py tests/test_causal_authority_product.py tests/test_evolution57_causal.py` (run in `/root/e60-venv`, which has `psycopg`)._

Environment: one Vultr host, Python 3.14.4, PostgreSQL 16.15 in a local container, no concurrency in the benchmark
loop. Artifact: `artifacts/evolution-60/bench.json`.

| operation | n | p50 ms | p95 ms | p99 ms |
|---|---|---|---|---|
| witness issue | 200 | 0.372 | 0.678 | 2.109 |
| witness verify | 200 | 0.365 | 0.55 | 0.872 |
| commit evaluate | 200 | 0.724 | 1.145 | 3.051 |
| SQLite commit | 100 | 4.272 | 8.821 | 12.274 |
| PostgreSQL commit | 100 | 59.682 | 156.231 | 271.858 |
| public HTTP demo | 15 | 294.748 | 565.826 | 1186.355 |

PostgreSQL opens a connection per commit in this test; that dominates its latency. No security check was removed for
speed. Concurrency throughput is reported separately as correctness tests (one winner), not as a throughput number.
