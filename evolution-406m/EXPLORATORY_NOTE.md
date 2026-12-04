# E406-M — exploratory negative (NOT published, NOT sealed)

**Status: withheld from publication.** E403-M (OMEGA-000000553) and E408-R (OMEGA-000000554)
already publish the "many agents, one governed memory, bounded RSI" result with far stronger
designs (E408-R: 99.83% vs 62.50% isolated, 96 poisoned clauses admitted ungoverned vs 0
governed, 5,760 sealed events). Publishing this pilot above them would be redundant and would
put a null result on the top of the homepage stack.

## What was measured (20 worlds, 2 salts, scripted deterministic analysts, 0 model calls)

| arm | mean sealed gain vs fixed start |
|---|---|
| SOLO_NOMEM | +0.3498 |
| SOLO_MEM | +0.3253 |
| TEAM_BLIND | +0.3025 |
| TEAM_MEM | +0.3025 |
| TEAM_BLIND_LIAR | +0.3375 |
| TEAM_MEM_LIAR | +0.3025 |
| HEURISTIC_MEM | +0.3820 |

- Governed vs blind transcript with no liar: **identical** (control passed).
- Under an oracle liar: governed **0.3025** vs blind **0.3375** — the defence did **not** raise
  capability in this design. Trust invariants held (forged result trusted 0 times), but the
  task did not reward governance.
- The real local-model arm (SmolLM2-135M) was **BLOCKED**: host load average ~50 on 8 cores,
  one batch exceeded two minutes. It is not claimed.

## Why it is kept

A limit on the stronger results: on a constructed bandit task with scripted analysts, governed
shared memory does not by itself create a capability gain; the compositional gain in E403-M/E408-R
comes from the task and the counterexample exchange, not from "memory" as a label. The open
question is whether a **real language model** making the choices changes that. It is not answered
by any published study (all 0 model calls) and is the next experiment, not a claim.

Artifacts: `artifacts/e406m/` (run report, ledger, salts, pilots). Engine: `cain/cain2027/e406m/`.
No page, snapshot, claim, seal or homepage block was created.
