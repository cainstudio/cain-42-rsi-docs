# GROW-1 — Constructive growth of the research process

**Status line: AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED**

**Verdict: PARTIAL.** Sealed: no (offline verifier 34/34; tamper 8/8; **not OMEGA-sealed**).

## The question

Every prior Level E study (LEV-1, LEV-2, LEVEL-E-3/4/5/6, LEV-E9) searched a **fixed** operator
space. In a fixed space compounding is capped at the optimum, so "no compounding" was partly a
property of the design. RDE-1 extended the space once, by hand, and a random draw from the
extended space matched the search. The untested question:

> Can the process **grow its own mechanism library from a measured diagnosis**, and does that
> beat (a) the frozen process, (b) spending the same budget on the library it already has, and
> (c) random construction — and does a second cycle compound?

## Design

- Sparse-discovery campaign over 40 candidate improvements, 3 genuinely beneficial, 2,400 row
  evaluations per campaign, yield `+1` per true promotion and `-0.5` per false promotion.
- Three regimes assigned per world from the salt: `plain`, `shock` (shared mean-zero shock),
  `hetero` (shared shock with candidate-specific loadings). A null reference panel can remove the
  shock; it costs budget and hurts in `plain`. That trade-off is the structure to be discovered.
- **Declared library:** 12 base policies. **Declared repair grammar:** 6 compositions
  (`pair_on`, `pair_auto`, `cv_auto`, `realloc`, `thresh_low`, `thresh_high`).
- **Growth:** diagnose the regime gap on 24 dev worlds, construct the top 3 repairs, verify the
  top 2 on 24 disjoint verify worlds, admit only those beating the incumbent by 0.02. Repeat once
  on the improved process (G2).
- **Arms:** A frozen default · B random construction (same count) · C equal-campaign fixed library
  · D G0 (best of the declared library) · E G1 (one growth cycle) · F G2 (two cycles) · ORACLE.
- **Power:** n sized from the pilot's **decisive** contrast (E − C): sd 0.890 → **n = 972 sealed
  worlds per arm per salt**, planned MDE **0.080 ≤ SESOI 0.10**. Two committed salts.
- 0 model calls, $0, one host, 383.6 s.

## Result (pooled over both salts, n = 1,944 paired worlds)

| contrast | mean | 95% CI | p (one-sided) | Holm | MDE | supported |
|---|---|---|---|---|---|---|
| E − frozen | **+0.1289** | 0.0879 … 0.1698 | 3.6e-10 | 1.4e-9 | 0.059 | **yes** |
| E − equal-campaign fixed library | **−0.0669** | −0.1103 … −0.0234 | 0.999 | 1 | 0.062 | **no** |
| E − random construction | **−0.0190** | −0.0338 … −0.0043 | 0.994 | 1 | 0.021 | **no** |
| G2 − G1 (compounding) | **0.0000** | 0 … 0 | 1 | 1 | 0.000 | **no** |

Sealed means (salt 1 / salt 2): frozen 1.020 / 1.083; equal-campaign fixed **1.249 / 1.246**;
growth 1.184 / 1.177; oracle 2.063 / 2.072.

## What this establishes

1. Constructive growth **does** improve a weak frozen default (+0.129).
2. It **does not** beat spending the same campaign budget on the library it already has
   (−0.067, CI excludes zero). The growth gain is explained by evidence, not by the mechanism.
3. It is **worse than random construction** (−0.019). The diagnosis-guided repair is not doing
   the work; the admitted repairs barely change the selected policy.
4. It **does not compound**: the second cycle admits candidates that the dev selection never
   promotes, so G2 = G1 exactly.
5. The binding constraint is **selection evidence**, not mechanism diversity. This corroborates
   RSD-1 (80% of the line's contrasts underpowered) and LEVEL-E-9 with a direct equal-compute
   control and adequate power.

## What it does not establish

- It is a **constructed microcosm**, not real-world transfer and not general intelligence.
- The 12 base policies and 6 repairs are **operator-declared**. The organism selects and
  composes; it does not invent a new language. Demand 2 (invent mechanisms outside the declared
  grammar) is **not** satisfied.
- It is **one growth generation of two cycles**, not six or twelve generations.
- Two salts on one host; no external reviewer; **not OMEGA-sealed**.
- v1 was underpowered for its decisive contrast (realised MDE 0.131) and is preserved unsealed
  under `artifacts/grow/v1/`. v2 re-sized n from the decisive contrast and is the reported run.

## Integrity finding on the public squares

Audited on publication: **SQ02's sealed bundle is IOP-2 but its displayed content describes
OEL-1R; SQ03's bundle is META-1 but its content describes SIA-7; SQ04's bundle is ORG-1 but its
content describes DG7.** The displayed content of those squares does not match the sealed bundle
they cite — a concurrent-publisher overwrite of `content` without updating `bundle`/`seal`.
This record does not rewrite them; it reports the mismatch. The Level-E square (SQ03) is set to
its actual status, **NOT ESTABLISHED**, and the earlier `level_e` block (LEV-E1's gate repair
presented as compounding) is corrected with the reason stated.

## Next decisive experiment

The evidence now says the lever is **selection evidence per policy**, not the repair library. The
next test should hold the policy set fixed and vary only how much evidence each policy receives at
a fixed total budget — i.e. an allocation experiment on the *research* side, with the equal-campaign
control as the baseline. It must be powered on the decisive contrast before it runs.

## Files

`cain/grow/{domain,engine,policies,run}.py` · `artifacts/grow/` (prereg, freeze, pilot, rows,
report, `GROW_VERIFY.py`, `GROW_TAMPER.py`, bundle) · `scripts/evolution_grow/publish_grow.py` ·
`tests/test_grow.py` · page `/grow.html` on the three domains + HF.
