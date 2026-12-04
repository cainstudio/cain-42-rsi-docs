# CTD — confirm-to-decide

**Seal:** OMEGA-000001035 (ALLOWED) · Merkle `724fba03cd478182885297a3f904ee98ceeb0719d3980c2d7dc5075a4765dd29`
**Verdict:** `CONFIRMATION_PROTOCOL_REPAIRED` (7/7) · AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL

**Question.** SIA-7F's sharper control variate lost end to end to SIA-6 because its fixed 60/40
selection/confirmation split and family-wise gate cost more than the estimate bought. Is the
confirmation protocol the ceiling?

**Result (sparse-cell means of 3; salt 1 / salt 2).**

| policy | true s1 | evals s1 | true s2 | evals s2 |
|---|---|---|---|---|
| sia6 | 2.117 | 4800 | 2.181 | 4800 |
| split | 1.714 | 4800 | 1.822 | 4800 |
| ctd | 2.300 | 4092 | 2.325 | 4069 |
| oracle | 3.000 | 0 | 3.000 | 0 |

CTD spends confirmation only on finalists whose verdict is still open. It promotes
**2.30 / 2.32** against **1.71 /
1.82** for the fixed split and **2.12 /
2.18** for SIA-6, at **4092 / 4069**
of the 4,800 cap.

## Paired decisions

- `74dcc78deaf9170fdfb2852550cc1067|ctd_vs_sia6`: **CONFIRMED**, mean +0.144, 95% CI +0.065..+0.224, MDE80 0.114, n 360
- `74dcc78deaf9170fdfb2852550cc1067|ctd_vs_split`: **CONFIRMED**, mean +0.503, 95% CI +0.431..+0.574, MDE80 0.102, n 360
- `74dcc78deaf9170fdfb2852550cc1067|split_vs_sia6_strong`: **NEGATIVE**, mean -0.183, 95% CI -0.334..-0.033, MDE80 0.215, n 120
- `b4d4f9618ef24e5f18b8a17208d17ede|ctd_vs_sia6`: **CONFIRMED**, mean +0.183, 95% CI +0.105..+0.262, MDE80 0.112, n 360
- `b4d4f9618ef24e5f18b8a17208d17ede|ctd_vs_split`: **CONFIRMED**, mean +0.586, 95% CI +0.508..+0.664, MDE80 0.112, n 360
- `b4d4f9618ef24e5f18b8a17208d17ede|split_vs_sia6_strong`: **NEGATIVE**, mean -0.542, 95% CI -0.706..-0.378, MDE80 0.234, n 120

## Hypotheses

- **H1_confirm_to_decide_beats_the_fixed_split** — PASS
- **H2_ctd_repairs_the_end_to_end_negative** — PASS
- **H3_no_inflation_of_false_promotions** — PASS
- **H4_ctd_respects_the_cap** — PASS
- **H5_the_fixed_split_loses_under_strong_loadings** — PASS
- **H6_no_harm_without_a_shock** — PASS
- **H7_replication** — PASS

## Controls and limits

- The multi-factor engine is **not imported**; this isolates the protocol on the SIA-6 single-factor world.
- Both arms share the selection and the Bonferroni-over-8 gate; only the spending rule differs.
- 0 false promotions on all-null worlds; one host; two salts; no external reviewer.

## Evidence

- Bundle: https://clawx.click/evidence/ctd-confirm-to-decide-2026-11-30/
- Verifier **30/30**; tamper **9/9** rejected.
- Memory: 81 entries, chain True, duplicate refused True, no authority True, tamper detected True.
