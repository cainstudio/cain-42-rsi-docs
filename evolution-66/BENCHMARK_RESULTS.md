# Benchmark Results — E66

Implementation: `cain/aos/benchmark66.py`. Record: `artifacts/e66/benchmark.json`.

## Method

- Comparison: 3 lengths (10/50/100) × 20 seeds × 4 variants = 240 runs, synthetic deterministic workload,
  crash at 40%; same harness and baselines for all variants.
- Graph: 402-node DAG; measures order + critical path computation.
- Specialists: 8 workers × 8 tasks + duplicate + conflict, child authorization overhead.
- HTTP adapter: 20 requests to a local stub over real HTTP, labelled `LOCAL_HTTP_TEST`.
- Duration: E65 accelerated matrix (720/1,000/10,000 virtual hours) and a ~6 s actual short run.

Environment: single host, Python 3.14.4, SQLite stdlib, no model provider, no money spent.

## Results

| Variant | Verified | False success | Evidence |
|---|---|---|---|
| A single agent | 0/60 | 0 | 0.00 |
| B multi-agent | 0/60 | 0 | 0.00 |
| C memory+resume | 0/60 | 13 | 0.00 |
| D CAIN AOS | **60/60** | **0** | **60/60** |

| E66 addition | Result |
|---|---|
| Graph planning (402 nodes) | ~3 ms, critical path 402 nodes, 1,600 estimate-seconds |
| Specialists (8 workers, 64 tasks) | ~2,500–3,000 tasks/s (authorization + synthetic handler) |
| Duplicate/conflict detection | 1 duplicate group, 1 conflict task detected |
| HTTP adapter | p50 ~5.3 ms, p95 ~6.4 ms, class LOCAL_HTTP_TEST, cost $0 |
| Goal drift | 4/4 detected, 0 false positives (7-step sample) |
| Actual elapsed | ~6.0 s |
| Accelerated | 720 / 1,000 / 10,000 virtual hours |

## Statistical limits

Four variants, 60 runs each, one synthetic workload. Wilson intervals for AOS verified: [0.94, 1.00] from E65.
No confidence interval is claimed for graph/specialist/HTTP latency beyond the observed sample. This is a
control-behaviour benchmark, not an intelligence or industry comparison.

## Not measured

Model quality, real provider latency, monetary cost, multi-host throughput, storage/network quotas, production
p99, memory recall accuracy.
