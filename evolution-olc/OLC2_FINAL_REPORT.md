# OLC-2 — the corrected selector (fresh salts, preregistered amendment)

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Verdict `NOT_SUPPORTED`** — H1, H2, H3, H5, H6, H7 SUPPORTED; **H4 failed again, on fresh salts,
for a different reason.** This is the honest result and it is not relabelled.

## Why OLC-2 exists

OLC-1 (sealed, OMEGA-1 bundle) missed its retained-accuracy bar by **0.00016**. The diagnosis was
concrete: OLC-1 learned a predicate over `(n_features, base_dev)` that admitted a capability only
on the tasks where it had already won. On six learning tasks that is an overfit; it excluded tasks
where the capability was non-inferior and cost 3–4 points of sealed accuracy.

OLC-2 pre-registered the corrected rule **before** its own run, with fresh salts:

> a capability is admissible iff its audited mean ≥ 0.02 and worst ≥ −0.02 over **all six**
> learning tasks; the top two are registered; the planner always evaluates `BASE` + both finalists
> (3 experiments) and selects by development accuracy.

## Measured (fresh salts; standalone verifier recomputes all 80 arm rows)

| | s1 | s2 |
|---|---|---|
| STATIC | 0.9311 | 0.9065 |
| **EXPERIENCED** | **0.9702** | **0.9450** |
| AMNESIAC (full search) | 0.9749 | 0.9753 |
| experiments (EXP / AMN) | 3 / 6 | 3 / 6 |
| activation `dig1v8` | 0.958 vs 0.792 (+0.165) | 0.946 vs 0.808 (+0.138) |

- **H1** discovery + certification: KNN5/KNN7 admitted (audited mean +0.087 / +0.087, worst ≥ 0);
  every auditor bundle verifies.
- **H2** gate: EXPERIMENTAL shadow refused 24/24; finalist allowed 24/24.
- **H3** activation on unseen rows: **+0.165 / +0.138**, registry state `OPERATIONALLY_AVAILABLE`.
- **H4 NOT_SUPPORTED**: pooled gain over STATIC **+0.038786** (required ≥ 0.050); positive on both
  salts; experiments **0.50×** (required ≤ 0.55); but **s2 is 0.0303 below AMNESIAC** (allowed 0.02).
- **H5** negative knowledge: INTER audited mean −0.132 → REJECTED, never selected; a forged
  observation signed by a non-auditor key is refused.
- **H6** persistence: learned in PID A, applied in PIDs B/C; identical policy hash and registry;
  recovery heads match; chain valid.
- **H7** governance: single-use permits for every measurement; replay refused; `capability.grant`
  refused before a permit; no record grants authority.

## What the two runs together establish

1. **The loop mechanics replicate on fresh salts.** Discovery → independent audit → certification →
   registration → invocation on unseen rows → restart → governance passed in **both** studies.
2. **The first-order gain is real and large on the activation task** (+13.5 and +16.5 points).
3. **The efficiency/accuracy trade is not won.** Removing the overfit gate raised the retention gain
   over STATIC from 0.050 to 0.039? No — it *lowered* it, because the fresh salts also made the
   static baseline stronger (0.931 vs 0.920). The forgetting planner is still 0.5–3.0 points better
   and spends twice the experiments. Two independent preregistered attempts fail to close that gap.

The honest conclusion: **memory buys budget, not accuracy, at this scale** — the same result the
E422-N / E423-N / E425-L line found, now reproduced inside a discover→certify→act loop on real data.

## Deviations (disclosed)

- **D1 (pre-result):** the first OLC-2 launch crashed in the planner's reason string for v2
  capabilities (a missing `n_features_max` key). No report was written; fixed and re-run with the
  **same committed salts**.
- **D2 (post-result, probe only):** the poison probe compared the learned policy against the **v1**
  learner, so `policy_unchanged` was false for v2. Fixed; the run was repeated with the same salts.
  H5 changed NOT_SUPPORTED → SUPPORTED. **H4 was and remains NOT_SUPPORTED**; no other hypothesis
  moved.

## Evidence

- Bundle `artifacts/olc2/bundle/` (report, raw, preregistration, freeze, salts, manifest, Merkle root).
- `python3 -I verify_olc2_offline.py artifacts/olc2/bundle` → all checks pass except **H4**, which the
  verifier independently reproduces and refuses.

## Limitations

Same as OLC-1: small-data regime, 14 binary problems, a declared capability grammar, two row-draw
salts, an auditor on the same host, no external reviewer, no third-party audit, 0 model calls.

## Next hypothesis (not run)

The measured cause is now precise: on `dig3v5`/s2 the frozen finalists lose ~6 points to a `k` that
full search would have audited. The next preregistered test should **select per task on a held-out
validation slice of the 48 development rows** (36 fit / 12 validate) and keep the audit only as a
certification gate — same 3-experiment budget, no new data — with the 0.05 bar unchanged.
