# RCA-1 — Root cause of the RSI plateau on the constructed substrate

**Status: AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED**
**Verdict: SUBSTRATE_LIMITED.** Measurement record, not a selection experiment. Not OMEGA-sealed
(offline verifier 24/24).

## The chain that produced this record

| study | question | result |
|---|---|---|
| GROW-1 | can the process grow its own mechanism library and compound? | **PARTIAL**: +0.129 over frozen, **−0.067 vs equal-compute fixed**, **−0.019 vs random**, **0.000 compounding** |
| EVAL-1 | at a fixed budget, does evidence allocation beat uniform? | **INFORMATIVE_NULL**: best allocation +0.010 (p 0.23); 8.3× compute buys +0.046/+0.027 |
| COND-0 | is a regime-conditional policy worth a selection run? | **BELOW_SESOI**: ceiling +0.032/+0.002 |
| RCA-1 | why do all three fail? | **SUBSTRATE_LIMITED** |

## The measurement

On the same 1,031 sealed worlds per salt, two salts:

1. **Policy-space dominance.** Best policy minus second best is **+0.015 / +0.027**, while best
   minus median is **+0.154 / +0.166**. The 12-policy set is not flat; it is dominated by one
   member (`b05_wide16` / `b06_lowthresh`). Selection over it is nearly a no-op.

2. **Regime structure.** The gain a conditional policy could exploit, per regime, is:
   - plain: **0.000** (the base policy is already best)
   - shock: **+0.142 / +0.014**
   - hetero: **+0.041 / +0.005**

   Weighting by regime frequency gives the **perfect-detector ceiling**: **+0.061 / +0.006** —
   **below the declared SESOI of 0.10 on both salts.**

## The root cause

**Even a perfect regime detector cannot reach a decision-grade gain on this substrate.** Therefore
no growth, allocation, composition or selection mechanism over this policy set can be decision-grade.
The ceiling is the task, not the improver.

This explains the historical plateaus (LEV-1/2, E3–E9, ORG-1/2, META-1, IOP-2) with one measured
cause rather than a series of separate nulls: the operator-declared substrate saturates because one
member dominates and the regime structure is weak and unstable.

## Ranked bottlenecks

1. **Substrate degeneracy** — one policy dominates; selection and composition have almost nothing to gain.
2. **Weak regime structure** — the exploitable effects are ~0.14 on one salt and ~0.01 on the other.
3. **Operator-declared finite policy space** — already nearly saturated at 288 campaigns.
4. **Evidence volume** — 8.3× compute buys ~3 points; not the lever.
5. **Statistical power** — earlier Level E runs were underpowered; these were powered and still null.

## What this does not establish

- It is a measurement on one constructed microcosm and one policy family.
- It does not show that RSI is impossible — it shows that *this substrate* cannot support a
  decision-grade improvement, so an improver cannot be evaluated here.
- Deterministic agents; 0 model calls; two salts on one host; no external reviewer; not sealed.

## The next experiment this implies

A **non-degenerate substrate**: either a real surface (ARC-AGI-1 public eval, where the baseline is
15/400 and a 5-point SESOI is decidable at n=400 with MDE ≈ 4.4 points), or a constructed task
family where *no single policy dominates* and the regime effect exceeds 0.10 with replication. The
next run must first measure the perfect-detector ceiling and refuse to run if it is below the SESOI.

## Files

`cain/grow/rca1.py` · `artifacts/rca1/` · `scripts/evolution_rca1/publish_rca1.py` ·
`/rca1.html` on the three domains + HF · claim `C-RCA1`.
