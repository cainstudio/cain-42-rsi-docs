# LEVEL-E-1 — Preregistration (no result claimed)

Status: **DESIGN FROZEN, NOT RUN.** This document is a preregistration, not evidence.
Status line: **AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL.**

## Question

Does an improver that has itself been improved produce **better future improvers** than the
original improver applied to the same evidence at the same budget?

This is the Level E gate. A higher object-level score does **not** satisfy it.

## What LEV-1 did and why it failed

LEV-1 tuned a research process on its own failures and measured the tuned process's task score.
That shows *object-level* improvement (Level 1). It cannot show that the process is better at
*producing improvements*, because the endpoint was the task, not the process's output quality.

## Design

- **Object task.** Identify the true rule in a pool of 40 candidate truth tables (1 truth,
  39 decoys differing on 2–16 of 256 rows). A process promotes the candidate with the best
  score on `n` fresh rows if that score is at least `τ`.
- **Process P.** A pair `(n, τ)` with `n ∈ {8,16,32,64,128}`, `τ ∈ {0.70,0.75,0.80,0.85}`.
  P0 is frozen at `(16, 0.75)`.
- **Improvement step.** `Apply(P, E)` = grid search over the 20 variants, scored on evidence
  set `E` (meta-dev campaigns), subject to an independent verify split; the variant is adopted
  only if it beats `P` on the verify split. The step is identical in every generation.
- **Generation 1.** `P1 = Apply(P0, E0)` where `E0` is P0's own failure record.
- **Generation 2 (the Level E test).** `P2 = Apply(P1, E1)` where `E1` is P1's own failure record.
- **Control.** `C2 = Apply(P0, E1)` — the original process applied to the *same* `E1` at the
  same budget. `C2` isolates "the improver got better" from "the evidence got better".

## Endpoint

Number of **independently verified** object-level improvements (exact rule found) produced per
fixed campaign budget, on **held-out families** never used by P0, P1 or the tuner.

## Pre-registered gates (all four, both salts)

- **G1** `P1 > P0` on held-out (Level 1).
- **G2** `P2 > C2` on held-out — **the Level E gate**; a tie or loss means Level E is NOT PROVEN.
- **G3** budgets matched within 2% (row reads, verified).
- **G4** two committed salts, paired unit = campaign, MDE declared before the run, decision
  class `CONFIRMED / INFORMATIVE_NULL / UNDERPOWERED / NEGATIVE`.

## Falsifier

If `P2 ≈ C2`, the improvement machinery did not improve; Level E remains **NOT PROVEN** and
that is the published result, with the full curve and both failure records preserved.

## Limits to state on publication

- constructed selection task; process space is a 20-point grid, not arbitrary code
- the improvement step is a fixed tuner, so a null result may reflect the tuner, not recursion
- two salts, one host; no external reviewer

## Why this is the next experiment, not another rung

DEPTH-1 (OMEGA-000001351) measured the marginal value of an extra evaluation level under a
fixed budget: it peaks at 5–6 and decays. Any claim of 20/50/100 levels must beat that curve.
LEVEL-E-1 asks the prior question — whether the *improver* improves at all — before more depth
is built on top of it.
