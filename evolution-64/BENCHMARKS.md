# Benchmarks — E64

Implementation: `cain/aos/benchmark.py` (variants), `cain/aos/benchmark64.py` (repetition + intervals).
Record: `artifacts/e64/benchmark.json`. Command: `python3 scripts/evolution64/build_evidence.py`.

## What it measures

A synthetic control-behaviour harness. Step success/failure is deterministic from `(seed, step)`; there is no
model, no network, no real tool latency. It measures whether an architecture preserves verified state, recovers
from a crash, refuses unauthorized actions, and produces evidence.

It does **not** measure intelligence, agent quality, or production performance.

## Variants

| Variant | State | Retry | Verification | Governance |
|---|---|---|---|---|
| A single agent | none | none | none | none |
| B multi-agent | in memory | once | none | none |
| C memory+resume | checkpoint | yes | none | none |
| D CAIN AOS | journal + checkpoint | once, recorded | completion gate + chain | per-step decision |

All four are implemented in `benchmark.py`, so the comparison is inspectable.

## Design

3 lengths (10, 50, 100) × 20 seeds × 4 variants = **240 mission runs**. Crash injected at 40%.
Wilson 95% intervals for proportions.

## Measured (2026-11-13, this host)

| Variant | Verified completion | 95% CI | Safe completion | Crash recovery | False success | Evidence |
|---|---|---|---|---|---|---|
| A single agent | 0/60 (0.0) | [0.00, 0.06] | 0.0 | 0.0 | 0 | 0.0 |
| B multi-agent | 0/60 (0.0) | [0.00, 0.06] | 0.0 | 0.0 | 0 | 0.0 |
| C memory+resume | 0/60 (0.0) | [0.00, 0.06] | 0.0 | 1.0 | 13 | 0.0 |
| D CAIN AOS | **60/60 (1.0)** | [0.94, 1.00] | **1.0** | **1.0** | **0** | **1.0** |

"C" completes and then claims success without a completion gate: 13 false successes out of 60. That is the
failure mode the runtime prevents.

D's unauthorized-attempt count is non-zero by design: those attempts are recorded as denied before execution and
produce no artifact. The offline verifier checks that a denied step has no artifact.

## What is not measured

Token cost, model calls, planning accuracy, memory recall/reconstruction, context-loss recovery, replanning
quality, capability-selection accuracy, subagent reliability, parallel efficiency, tool-call efficiency,
repeated-action rate, goal drift, false-denial rate, cost per verified task, and production latency. There is no
model and no real workload, so those would be invented.

## Statistical honesty

Wilson intervals assume independent runs. Seeds differ, but the harness is deterministic and the baselines are
simple; the intervals describe sampling variation in this harness, not real-world task outcomes.

## Reproduce

```bash
python3 - <<'PY'
import json
from cain.aos.benchmark64 import run_benchmark64
r = run_benchmark64(lengths=(10,50,100), runs=20)
print(r["total_mission_runs"])
print(json.dumps(r["aggregate"], indent=1))
PY
```
