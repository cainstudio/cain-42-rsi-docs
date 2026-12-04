# Evolution 378-A — The Source-Diversity Effect Size

**Status: AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL.** A preregistered **meta-analysis**, not a new
experimental capability; **verdict: `SOURCE_DIVERSITY_EFFECT_SIZE_SUPPORTED`**, 0 new worlds, 0 model calls.

## Question

E373-A, E374-A and E376-A measured the same contrast — a correlated source versus a majority that
includes clean sources — and all returned NOT_SUPPORTED on one-episode misses even when the mechanism
was large. What is the pooled **paired** effect, with its uncertainty?

## Design

- 192 paired rows, paired by salt/panel/index:
  - E373A: share 0 − share 25 (48 pairs)
  - E374A: ABC − A_ONLY (48)
  - E376A: ABC − A_ONLY (96)
- `d_i = y_majority,i − y_correlated,i`; bootstrap 95% CI (10,000 resamples, committed salt);
  Wilson intervals; per-study breakdown; Cochran's Q / I².

## Result

| quantity | value |
|---|---|
| pairs | 192 |
| majority correct | 163/192 = **0.849** (Wilson 0.792–0.893) |
| correlated single correct | 46/192 = **0.240** (Wilson 0.185–0.305) |
| paired risk difference | **+0.609** (95% CI 0.537–0.677) |
| heterogeneity | I² 13.3% |

Per study d: E373A +0.708, E374A +0.729, E376A +0.500. The effect is positive in every study.

The finding: **the source-diversity effect is large and robust; the fixed-gate verdicts were
underpowered.** This synthesis does **not** relabel the sealed E373-A/E374-A/E376-A verdicts.

## Evidence

- Bundle: https://clawx.click/evidence/e378a-effect-size-2026-11-26/
- Page: https://cainstudio.online/e378a.html
- **OMEGA-000000429 ALLOWED** · Merkle `6da9dfab…` · verifier **24/24** · tamper **19/19**.
- Tests `tests/test_e378a.py` (7 pass).

## Limits

A synthesis of three constructed experiments from the same project; no new experimental worlds; the
three studies share a world family and a designed data coalition, not a model; the bootstrap is over
observed pairs; no external reviewer. Rows are a design cost, not money or latency; engine source
withheld; external reviewer **NOT OBTAINED**. The effect is not an external benchmark.
