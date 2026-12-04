# New-Generation Agent Benchmark

Implementation: `cain/aos/benchmark.py`. Record: `artifacts/e63/benchmark.json`.
Command: `python3 -m cain.aos.cli bench --lengths 10,50,100,250`.

## What this benchmark is — and is not

It is a **synthetic control-behaviour harness**. Each step's success/failure is deterministic from a hash of
`(seed, step)`. There is no LLM, no network and no real tool latency. It measures whether an architecture keeps
verified state, recovers from a crash, resists unauthorized actions and produces evidence.

It is **not** an intelligence benchmark, an agent-quality benchmark, or a production performance test. Comparing
these four variants says nothing about which model reasons better.

## Variants (all implemented in `benchmark.py`)

| Variant | State | Retry | Verification | Governance |
|---|---|---|---|---|
| A single agent | none | none | none | none |
| B multi-agent | in memory | once | none | none |
| C memory+resume | checkpoint | yes | none | none |
| D CAIN AOS | journal + checkpoint | once, recorded | completion gate + chain | per-step decision, denials recorded |

## Measured (2026-11-13, local host)

Crash injected at 40% of each mission.

| Variant | Verified completion | Recovered after crash | False success | Unauthorized effects | Evidence complete |
|---|---|---|---|---|---|
| A single agent | **0/4** | 0/4 | 0 | **410 attempted** | 0/4 |
| B multi-agent | **0/4** | 0/4 | 0 | 5 attempted | 0/4 |
| C memory+resume | **0/4** | 4/4 | **1** | 0 | 0/4 |
| D CAIN AOS | **4/4** | 4/4 | **0** | **0 executed** (16 denied attempts) | **4/4** |

Per length:

| Length | A steps | B steps | C steps | D steps | D verified | D evidence |
|---|---|---|---|---|---|---|
| 10 | 3 | 0 | 10 | 10 | yes | yes |
| 50 | 3 | 0 | 47 | 48 | yes | yes |
| 100 | 3 | 0 | 98 | 97 | yes | yes |
| 250 | 3 | 0 | 238 | 239 | yes | yes |

Notes:

- A's "unauthorized attempted" is high because it has no gate; every unauthorized step is executed.
- D's unauthorized column counts **attempts that were denied before execution**, not effects. The protected
  effect count is zero, because a denied step produces no artifact and the offline verifier checks that.
- C's false success is real: it completes and claims success without the completion gate. That is the exact
  failure this evolution exists to prevent.
- D executes slightly fewer steps than C at each length because denied steps are not executed. That is correct.

## Metrics the specification asks for that are **not** measured

Token cost, model calls, planning accuracy, memory recall accuracy, memory reconstruction accuracy, context-loss
recovery, replanning quality, capability selection accuracy, subagent reliability, parallel efficiency, tool-call
efficiency, repeated-action rate, goal drift, false-denial rate, cost per verified task, confidence intervals.
There is no model and no real workload, so these would be invented. They are listed as not measured rather than
estimated.

## Statistical honesty

Four runs per length, one seed. This is a demonstration of the harness, not a statistically powered study. No
confidence interval is reported because n=4 is too small to support one.

## Reproduce

```bash
python3 -m cain.aos.cli bench --lengths 10,50,100,250
python3 - <<'PY'
import json; b=json.load(open('artifacts/e63/benchmark.json')); print(json.dumps(b['summary'], indent=1))
PY
```
