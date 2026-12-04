# Performance benchmarks

_Generated from `artifacts/evolution-57/report.json` (run 2026-11-12T18:43:03Z, git `2ed3038756`, 89.0 s). Re-generate: `python3 -m cain.causal_authority.run && python3 scripts/evolution57/build_reports.py`._

Host vultr, CPython 3.14.4, SQLite WAL on local disk, shared development machine. ms, p50 / p95 / p99.

| Measurement | p50 / p95 / p99 | n |
|---|---|---|
| authorize (chain verify + trajectory + flow + token + DECISION node) | 3.584 / 4.712 / 5.453 | 300 |
| commit (full revalidation + write in one transaction) | 5.197 / 6.733 / 7.931 | 300 |
| end to end | 8.864 / 11.411 / 13.271 | 300 |

Single-thread throughput 109.7 commits/s; graph size at end 1208 nodes.
Delegation verification by depth (ms): 2: 1.905, 4: 3.278, 8: 6.655, 16: 9.884.
Revocation propagation (SIMULATED): connected p50 30.0 ms, all replicas incl. the disconnected one denying by 1805.0 ms.

Bottlenecks: the commit takes SQLite's single writer lock (`BEGIN IMMEDIATE`), so commits serialize — correctness first; chain verification is linear in depth; an early build used linear scans for identity lookups and ran at ~168 ms end to end before the index tables were added.
