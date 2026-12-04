# EVAL-1 — Evidence allocation at a fixed total budget

**Status: AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED**
**Verdict: INFORMATIVE_NULL.** Not OMEGA-sealed (offline verifier 52/52; tamper 8/8).

## Why this experiment

GROW-1 (PARTIAL) concluded that the binding constraint was *selection evidence per policy*, not
mechanism diversity, and named the next test: hold the policy set fixed and vary only how the
selection budget is allocated. EVAL-1 runs that test.

## Design

Twelve declared policies, a **fixed total of 288 campaign-evaluations per arm**, two committed
salts, and n sized from a pilot on the decisive contrast (n = 1,031; planned MDE 0.080 ≤ SESOI 0.10).

| arm | allocation |
|---|---|
| UNIFORM | 24 worlds each |
| HALVING | 12×6 → top6×18 → top3×36 |
| SCREEN_CONFIRM | 12×8 → top3×64 |
| CTD | screen 12×8, then 8-world batches for the top 3 until the leader separates (2 SE) or the budget ends |
| RANDOM_ALLOC | the same 288 at random |
| ORACLE | every policy on 200 worlds (2400 campaigns; **not** budget-matched, a selection-quality reference) |

Endpoint: sealed yield of the selected policy.

## Result

| contrast | mean | 95% CI | p | supported |
|---|---|---|---|---|
| HALVING − UNIFORM | −0.021 | — | 0.92 | no |
| CTD − UNIFORM | −0.046 | — | 1.00 | no |
| CTD − HALVING | −0.024 | — | 0.94 | no |
| best allocation − UNIFORM | **+0.010** | — | 0.23 | **no** |

Sealed means (salt 1 / salt 2): uniform 1.161 / 1.215; halving 1.181 / 1.152;
screen-confirm 1.181 / 1.215; CTD 1.069 / 1.215; random 0.992 / 1.041;
**ORACLE 1.207 / 1.242**.

## What it establishes

1. At an equal total budget, **no allocation beats uniform** by the declared effect size.
2. **8.3× the compute** (ORACLE, 2,400 vs 288) buys only **+0.046 / +0.027** over uniform.
3. Therefore **neither allocation nor evidence volume is the lever** on this policy set. The
   selection ceiling is nearly saturated.
4. This **refutes GROW-1's proposed next step**: the bottleneck is upstream — the policy space and
   the task — not the research schedule.

## What it does not establish

- Constructed microcosm; one policy set; deterministic agents; 0 model calls.
- ORACLE is not budget-matched.
- Two salts on one host; no external reviewer; **not OMEGA-sealed**.
- **v1 contained two engine bugs** — ORACLE computed evaluations but never stored them (so it picked
  index 0 by tie-break), and CTD's standard error was wrong so it stopped after one batch. Both were
  found by inspecting the run, fixed, and the study re-run with the **same committed salts**; v1 is
  preserved unsealed under `artifacts/eval1/v1/`. The verifier now re-runs the allocation and checks
  the selected policy name and the spend per arm, so this class of error fails the record.

## Next decisive experiment

The two levers tested so far (mechanism growth, allocation/evidence) both fail. The remaining
candidate is the **policy space itself**: a heterogeneous set in which policies are conditional on
a measured regime, so that the ceiling is not a single fixed policy. That is a new mechanism, not a
schedule, and it must be powered on the decisive contrast before it runs.

## Files

`cain/grow/eval1.py` · `artifacts/eval1/` · `scripts/evolution_eval1/publish_eval1.py` ·
`/eval1.html` on the three domains + HF · claim `C-EVAL1`.
