# LEVEL-E-2 — A–G matched campaign (preregistration, NOT RUN)

Status: **DESIGN FROZEN, NOT EXECUTED.** No result is claimed. Status line:
**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL.**

## Why this is the highest-value experiment

LEVEL-E-1 (OMEGA-000001444) measured `P2 = Apply(P1, E1)` against `C2 = Apply(P0, E1)`
and found them **identical** on both salts (gain 0.000, MDE 0.000). Its improvement operator
was a fixed 20-point grid, so the null indicts that operator class rather than recursion in
general. LEVEL-E-1's own limits say so. The decisive open question is therefore:

> Does an operator that **rewrites its own search procedure** produce better future
> improvers than the original operator on the same evidence at the same budget?

DEPTH-1 (1351) bounds the alternative explanation: extra evaluation depth stops paying at
5–6 levels, so a gain cannot come from simply stacking more stages.

## Arms (all at equal row-evaluation budget, verified)

- **A** frozen P0 (16, 0.75).
- **B** randomized operator (same number of edits, chosen at random).
- **C** compute-matched stronger search (P0 with 4× grid resolution, same total rows).
- **D** human-designed library (the 20-point grid of LEVEL-E-1).
- **E** experience-guided **fixed** operator (LEVEL-E-1's P2).
- **F** self-rewriting operator: may replace its own scoring/selection rule from a declared
  operator grammar (≤ 3 rewrites), admitted only on an independent verify split.
- **G** repeated self-rewrite (two generations of F).

## Endpoint and gates

Endpoint: independently verified object-level improvements per campaign on **held-out**
families, 6 generations, fresh salts, two lineages.

- **E1** `F > E` (rewriting beats fixed tuning on the same evidence).
- **E2** `G > F` (the rewritten operator rewrites itself again and gains).
- **E3** `F > C` and `F > B` (not explained by compute or randomness).
- **E4** budgets equal within 2%; **E5** retention after restart; **E6** transfer to an
  unseen family; **E7** adversarial control: a poisoned operator library must be rejected.

SESOI 0.05; paired unit = campaign; MDE declared before the run; Holm over E1–E3;
stopping rule: stop at the first generation whose gain is below SESOI.

## Falsifier

If `F ≈ E` or `G ≈ F`, then rewriting does not escape the fixed point either, and the
published conclusion becomes: *the current operator grammar is the binding constraint* —
not depth, not evidence, not budget.

## Limits to publish regardless of outcome

constructed task; declared operator grammar (the organism rewrites within it, it does not
invent a language); same team; two salts; one host; no external reviewer.
