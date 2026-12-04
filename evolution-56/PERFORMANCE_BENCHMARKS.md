# Performance benchmarks

_Generated from `artifacts/evolution-56/report.json` (run started 2026-11-12T18:34:04Z, git `b6cfd0c4e9`, 536.9 s). Re-generate: `python3 -m cain.assurance.e56.cli cycle && python3 scripts/evolution56/build_reports.py`._

Host: vultr, CPython 3.14.4. Shared development host; numbers vary run to run. p50 / p95 / p99 in milliseconds unless stated.

| Measurement | p50 / p95 / p99 | n |
|---|---|---|
| static analysis (full target set) | 421.3355 / 457.5709 / 457.5709 | 7 |
| Z3 suite (9 models) | 226.4957 / 230.0296 / 230.0296 | 7 |
| model check depth 12 | 3.0843 / 3.5573 / 3.5573 | 7 |
| policy analysis | 0.0205 / 0.0435 / 0.0621 | 50 |
| policy impact analysis | 1.1742 / 1.2914 / 1.3337 | 20 |
| evidence generation (manifest bundle) | 27.6728 / 31.4415 / 31.8011 | 15 |
| evidence verification (incl. interpreter start) | 135.3436 / 148.5445 / 152.6109 | 15 |
| authorize hot path, assurance idle | 1.8236 / 2.4837 / 3.0852 | 400 |
| authorize hot path, assurance running | 1.799 / 3.6208 / 7.5495 | 400 |

Fuzz throughput: 11090.6 inputs/s. Recovery: verified instance restart 116.91 ms; evidence index rebuild 3.46 ms.
Deployment verification (seconds per release through all stages): {"v1": 0.844, "v2": 0.889, "v3-scope-widened-in-prod-only": 0.542}.
Research detector timings (s): {"deps": 32.061, "fuzz": 1.09, "mutation": 1.353, "probes": 0.025, "secrets": 0.702, "static": 0.563}. TLC: {"INCONCLUSIVE_TIMEOUT": 4, "PASS": 5}.

The assurance engine runs as a separate process and is not on the authorization path; the hot-path rows measure the local reference boundary over HTTP on 127.0.0.1, not the production gateway.
