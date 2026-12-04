# OLC-3 — one budgeted confirmation on the prior-chosen finalist (fresh salts)

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Verdict `NOT_SUPPORTED`.** H1, H2, H3, H5, H6, H7 SUPPORTED. **H4 failed on the
non-inferiority clause only**: the confirmation planner is non-inferior on salt 1 (+0.6 points)
and **2.4 points behind** the forgetting full-search planner on salt 2 (allowed 1.0).

## Mechanism

Admission as OLC-2 (judge on all audited outcomes). The planner evaluates `BASE` + both finalists
on the 48 development rows (**3 experiments**), takes the development-best, spends **one**
independent confirmation on that finalist, and applies it only if its audited gain ≥ 0.02.
Full search (`AMNESIAC`) evaluates six capabilities and confirms two.

## Measured (fresh salts; standalone verifier recomputes all 80 arm rows)

| | s1 | s2 |
|---|---|---|
| STATIC | 0.9263 | 0.9042 |
| **EXPERIENCED (3 exp + 1 confirmation)** | **0.9799** | **0.9551** |
| AMNESIAC (6 exp + 2 confirmations) | 0.9739 | 0.9792 |
| measurements (EXP / AMN) | 4 vs 8 | 4 vs 8 |

- **H4 pooled gain over STATIC: +0.0523** (bar 0.05) — **passes**; positive on both salts.
- **H4 budget: 0.453×** AMNESIAC's measurements (bar ≤ 0.6) — **passes**.
- **H4 non-inferiority: −0.0060 on s1 (pass), −0.0241 on s2 (fail, allowance 0.01).**

`H1` KNN5/KNN1 admitted, signatures verify · `H2` shadow refused 24/24, finalist allowed 24/24 ·
`H3` activation `dig1v8` **+0.169 / +0.138** · `H5` INTER rejected and never selected; forged
observation refused · `H6` fresh-process recovery, same policy/registry, chain valid ·
`H7` single-use permits, replay refused, unlisted tool refused, no record grants authority.

## The three-study result (OLC-1, OLC-2, OLC-3)

| Study | Mechanism | Pooled retention | Budget | Accuracy vs full search |
|---|---|---|---|---|
| OLC-1 | feature/confidence admission gate | 0.04984 (**miss 0.00016**) | 0.32× | behind |
| OLC-2 | gate removed, dev-max selection | 0.03879 (fail) | 0.50× | 0.5 / 3.0 pts behind |
| OLC-3 | one confirmation on the dev-best finalist | **0.05230 (pass)** | **0.45×** | **+0.6 / −2.4 pts** |

**What replicates:** the loop mechanics (discover → independent audit → certify → register →
invoke on unseen rows → restart → governance) pass in all three studies; first-order activation
gain is large (+13.5 to +16.9 points); the budget saving is robust (45–68%).

**What does not:** accuracy parity with a planner that spends twice the measurements. The gap is
salt-dependent (−2.4 on s2, +0.6 on s1). Three preregistered attempts to close it failed.

**Honest conclusion:** at 14 tasks and 48 development rows, **memory buys budget; accuracy parity
is not established.** Further selector tweaks on these tasks would be overfitting. The next
experiment must increase the number of application tasks (or the development sample), not the
cleverness of the selector.

## Deviations (disclosed)

- **D1–D4 (pre-result):** four planner wiring defects while introducing the v3 path (`version`
  not stamped on the stored policy; three `== "v2"` checks that should have included `"v3"`;
  a probe comparing against the wrong learner version). Each crashed the run or produced a stale
  artifact; none produced a published result. Fixed, re-run with the **same committed salts**.
  The final bundle is the only one built from a completed run.
- No threshold, salt, task or hypothesis changed after the freeze.

## Evidence

- `artifacts/olc3/bundle/` — report, raw run, preregistration, engine freeze, salts, manifest,
  Merkle root `250ffce50890c2947b0b045906697478534db21cb01691a404556de3d538b92c`.
- `python3 -I verify_olc3_offline.py artifacts/olc3/bundle` → all checks pass **except H4**, which
  the verifier recomputes and refuses.

## Limits

Real tabular data, small-sample regime, declared capability grammar, two row-draw salts, auditor
on the same host, no external reviewer, no third-party audit, 0 model calls.
