# DG7 — Decision-grade discovery

**Seal:** OMEGA-000001029 (ALLOWED) · Merkle `277d2c02257e267c8e4d6c7dde5184bea2f1d15fb3f23884059367f4266e0b57`
**Verdict:** `DECISION_GRADE_DISCOVERY_SUPPORTED` (8/8) · AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL
**Question.** RSD-1 measured that 80% of the line's contrasts cannot decide a 5-point effect
(median MDE 16.4 points). SIA-1..6 changed how a fixed budget is allocated. DG7 changes **when a
campaign stops**: screen to eight survivors, then buy precision only for candidates whose verdict
against the declared SESOI is still open (Bonferroni over eight looks).

## Results (sparse-cell means; true promotions of 3)

| policy | true s1 | evals s1 | true s2 | evals s2 |
|---|---|---|---|---|
| halving4800 | 1.062 | 4800 | 1.094 | 4800 |
| cv4800 | 2.090 | 4800 | 2.137 | 4800 |
| cv9600 | 2.554 | 9590 | 2.550 | 9590 |
| decide | 2.621 | 4266 | 2.648 | 4318 |
| decide_raw | 1.817 | 8472 | 1.856 | 8598 |

DECIDE spends **44.4% / 45.0%** of the
9,600-evaluation cap while matching the fixed 9,600 policy (2.554 / 2.550).

## Paired decisions (RSD-1 four-outcome rule)

- `af0def17ebd3ae551ed6131cd4759dad|decide_vs_cv4800`: **CONFIRMED**, mean +0.531, 95% CI +0.441..+0.621, MDE80 0.129, n 480, n for 80% power 128
- `af0def17ebd3ae551ed6131cd4759dad|decide_vs_halving`: **CONFIRMED**, mean +1.558, 95% CI +1.468..+1.648, MDE80 0.129, n 480, n for 80% power 128
- `af0def17ebd3ae551ed6131cd4759dad|decide_vs_raw_strong`: **CONFIRMED**, mean +0.919, 95% CI +0.768..+1.069, MDE80 0.215, n 160, n for 80% power 741
- `fb5232cb8652734cd4835a59dce169b5|decide_vs_cv4800`: **CONFIRMED**, mean +0.510, 95% CI +0.425..+0.596, MDE80 0.122, n 480, n for 80% power 114
- `fb5232cb8652734cd4835a59dce169b5|decide_vs_halving`: **CONFIRMED**, mean +1.554, 95% CI +1.461..+1.647, MDE80 0.133, n 480, n for 80% power 136
- `fb5232cb8652734cd4835a59dce169b5|decide_vs_raw_strong`: **CONFIRMED**, mean +0.994, 95% CI +0.839..+1.149, MDE80 0.221, n 160, n for 80% power 785

## Hypotheses

- **H1_decide_promotes_more_true_than_halving** — PASS
- **H2_decide_reaches_the_two_x_result_at_under_sixty_percent_of_its_cost** — PASS
- **H3_no_inflation_of_false_promotions** — PASS
- **H4_no_harm_under_strong_loadings** — PASS
- **H5_control_variate_is_load_bearing** — PASS
- **H6_no_harm_without_a_shock** — PASS
- **H7_cap_and_determinism_respected** — PASS
- **H8_replication_of_the_primary_decision** — PASS

## Controls and what is not a win

- The raw-mean stopping control reaches **1.817 / 1.856**:
  the regression estimator, not the stopping schedule alone, carries the result.
- Without a shared shock DECIDE **2.413** vs halving **1.725**.
- All-null worlds: **0.0175** false promotions per world (salt 1).
- A candidate promoted at an early look is not re-audited; the corrected gate is the control.

## Evidence

- Signed bundle: https://clawx.click/evidence/dg7-decision-grade-2026-11-30/
- Verifier: **31/31** checks, no failures; tamper suite **9/9** rejected.
- Memory: 101 signed entries, chain valid True, duplicate refused True, no authority True, tamper detected True.
- 0 model calls; external review **NOT OBTAINED**.
