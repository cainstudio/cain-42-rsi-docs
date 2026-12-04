# Benchmarks

Implementation: `cain/aos/benchmark64.py`, `cain/aos/benchmark65.py`, `cain/aos/longrun.py`.
Record: `artifacts/e65/benchmark.json`.

## Three separate measurements

### 1. Comparison (240 runs)

3 lengths (10, 50, 100) × 20 seeds × 4 variants. Synthetic deterministic control workload; crash at 40%.
Baselines are implemented in `benchmark.py`, not designed to fail:

| Variant | Verified | Safe | Crash recovery | False success | Evidence |
|---|---|---|---|---|---|
| A single agent | 0.00 [0.00, 0.06] | 0.00 | 0.00 | 0 | 0.00 |
| B multi-agent | 0.00 [0.00, 0.06] | 0.00 | 0.00 | 0 | 0.00 |
| C memory+resume | 0.00 [0.00, 0.06] | 0.00 | 1.00 | 13 | 0.00 |
| D CAIN AOS | **1.00 [0.94, 1.00]** | **1.00** | **1.00** | **0** | **1.00** |

This measures governance/verification behaviour on a harness, not intelligence or market superiority.
C's 13 false successes are the failure mode the completion gate prevents.

### 2. Accelerated duration

| Tier | Mode | Virtual hours | Wall time | Completed | Duplicate effects | Recovered |
|---|---|---|---|---|---|---|
| actual_short | ACTUAL | — | 6.63 s | yes | 0 | yes |
| 720 h | ACCELERATED | 722 | 0.06 s | yes | 0 | yes |
| 1,000 h | ACCELERATED | 1,002 | 0.06 s | yes | 0 | yes |
| 10,000 h | ACCELERATED | 10,002 | 0.07 s | yes | 0 | yes |
| actual 1 h / 24 h / 72 h / 168 h | ACTUAL | — | — | **BLOCKED** | — | — |

The accelerated rows advance a virtual clock with injected worker crash, duplicate delivery, invalid output,
database restart, clock drift and network loss. **They are not elapsed hours.**

### 3. Goal drift

7 hand-written steps (4 off-mission, 3 legitimate): 4/4 detected, 0 false positives, on a lexical threshold of
0.25. Small sample; not semantic evaluation.

## Benchmark honesty

- The workload is synthetic; success is defined as verified completion with evidence.
- There is no model, provider, network or monetary cost. Do not read cost or intelligence into these numbers.
- Wilson intervals assume independent runs; the harness is deterministic and the baselines are simple.
- Run artifacts record every row: `artifacts/e65/benchmark.json`.

## Reproduce

```bash
python3 - <<'PY'
import json
from cain.aos.benchmark65 import run_benchmark65
r = run_benchmark65(lengths=(10,50,100), runs=20, actual_seconds=3.0)
print(r["methodology"]["comparison_runs"], r["goal_drift"])
print(r["comparison"]["aggregate"])
PY
```
