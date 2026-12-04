# OLC-4 — double the application evidence (16 tasks, 8 learning tasks, fresh salts)

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Verdict `NOT_SUPPORTED`.** H1, H2, H3, H5, H6, H7 SUPPORTED; **H4 failed again**, and on a larger
sample it is now a **stable** result rather than a salt artefact.

## Design

- 8 learning tasks, **16 application tasks** (digit pairs and breast_cancer; all ≥ 140 rows so the
  48 dev / 48 audit split leaves ≥ 40 sealed rows). Iris/wine pairs are excluded because they
  cannot support that split — the reason development rows stay at 48 instead of 96.
- Same v3 planner: `BASE` + both finalists on development rows (3 experiments), one independent
  confirmation on the development-best, apply only if its audited gain ≥ 0.02.
- Same bars: pooled retention ≥ 0.05, above STATIC on each salt, measurements ≤ 0.6× AMNESIAC,
  |EXP − AMN| ≤ 0.01 on each salt. Fresh salts, preregistered before the run.

## Measured (verifier recomputes all 160 arm rows from the salts)

| | s1 | s2 |
|---|---|---|
| STATIC | 0.9293 | 0.9239 |
| **EXPERIENCED** | **0.9712** | **0.9614** |
| AMNESIAC (full search) | 0.9831 | 0.9794 |
| measurements (EXP / AMN) | 3.63 vs 8 | 3.44 vs 8 |
| activation `dig1v8` | **0.942 vs 0.815 (+0.127)** | **0.965 vs 0.769 (+0.196)** |

- **H4 pooled retention +0.0397** (bar 0.05) — fails.
- **H4 budget 0.441×** (bar ≤ 0.6) — passes.
- **H4 non-inferiority −0.0119 (s1) / −0.0179 (s2)** (allowance 0.01) — fails.
- `H1` KNN7/KNN1 admitted, KNN5 and INTER rejected (INTER mean −0.229) · `H2` shadow refused 24/24,
  finalist allowed 24/24 · `H3` activation +0.127 / +0.196 · `H5` no INTER evaluation, forged
  observation refused · `H6` fresh-process recovery identical · `H7` permits, replay, unlisted tool,
  no authority.

## What the four studies now say

| Study | tasks | retention | budget | accuracy vs full search |
|---|---|---|---|---|
| OLC-1 | 8 | 0.04984 (miss 0.00016) | 0.32× | behind |
| OLC-2 | 8 | 0.03879 | 0.50× | 0.5 / 3.0 pts behind |
| OLC-3 | 8 | 0.05230 (pass) | 0.45× | +0.6 / −2.4 pts |
| **OLC-4** | **16** | **0.03969** | **0.44×** | **−1.2 / −1.8 pts** |

Doubling the evidence did not close the gap; it **narrowed and confirmed it**. The honest claim is
therefore the trade-off, not parity:

> one governed memory and one confirmation per task reach **95.8–98.4 %** of the full-search
> planner's sealed accuracy using **44 %** of its measurements. The remaining 1.2–1.8 points are
> what the extra four capability evaluations buy.

That is a real, measured product property. It is not "cumulative intelligence beats full search".

## Disclosed deviation (D1)

The first completed OLC-4 run silently used the **8-task** subset: the apply subprocess did not
inherit `--taskset`, so the sealed phase ran the OLC-3 task list while the report claimed 16. That run **passed all seven hypotheses** (retention +0.0585 at 0.46×). Its raw files were
overwritten by the re-run and are **not preserved**; only the console numbers are recorded in
`OLC4_DEVIATIONS.json`. It is **not** the pre-registered design and is not a result. The fix passes `--taskset` to the apply process; the bundle is the 16-task run only.

## Evidence

- `artifacts/olc4/bundle/` — report, raw, preregistration, freeze, salts, manifest,
  Merkle root `60068028defafd00b64d41deb43d5fe1cca8ead6e12d56acf0a54d294425fa68`.
- `python3 -I verify_olc4_offline.py artifacts/olc4/bundle` → all checks pass **except H4**, which
  the verifier recomputes and refuses.

## Limits

Real tabular data; a declared capability grammar; two row-draw salts; an auditor on the same host;
no external reviewer; no third-party audit; 0 model calls. Digit-pair tasks share a generator
family, so this is task-level, not domain-level, transfer.

## Next frontier

Stop tuning the selector on this family. Two options with evidence value:
1. **Audit budget instead of planner cleverness** — the confirmation is 48 rows; test whether 24
   rows (cheaper) preserves the 1.5-point gap or widens it. That prices verification, not policy.
2. **A different capability class** where the prior can be *wrong* in a measurable way (e.g.
   feature-selection vs regularisation), to test whether experience can be harmful, not only
   budget-saving.
