# OLC — the closed organism loop (real tabular data, 0 model calls)

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Verdict `NOT_SUPPORTED`** — six of seven hypotheses SUPPORTED; **H4 missed its preregistered
pooled threshold by 0.00016** (measured 0.049844, required 0.050000). The negative is published
unchanged. The loop itself — discovery, independent certification, registration, operational
invocation on unseen rows, restart persistence and governance — worked.

## The question

Can one persistent organism discover a capability on **real** tabular tasks, certify it with an
independent auditor, register it, invoke it on **new rows**, and use the audited outcomes to cut
the experiment budget on later tasks without losing the capability?

## Design (frozen before the sealed run)

- **Data:** scikit-learn's bundled real datasets (breast_cancer, wine, iris, digits). 14 binary
  problems; 48 development / 48 audit / remaining sealed rows per task, split from a committed salt.
- **Capabilities:** `BASE` (single-feature stump), `INTER` (pair-product stump), `KNN1/3/5/7`.
- **Phase 1 (salt s1):** six learning tasks; every capability is fitted on development rows and
  audited by a **separate OS process** with its own Ed25519 key. The organism derives an admission
  predicate per capability from the signed audited outcomes, certifies, and registers two finalists.
- **Phase 2 (a fresh OS process):** eight tasks never used in learning, on **both salts**, under five
  arms: `STATIC`, `GREEDY_DEV`, `AMNESIAC` (full search each task), `EXPERIENCED` (registry + learned
  policy), `FULL_AUDIT`.
- Every evaluation, audit and application runs under a **single-use JIT permit**.

## Results

| Hypothesis | Verdict | Measurement |
|---|---|---|
| H1 discovery + certification | **SUPPORTED** | KNN1/KNN5 admitted with audited mean +0.059 / +0.052 and worst ≥ 0.0; auditor signatures verified |
| H2 certification gate | **SUPPORTED** | EXPERIMENTAL shadow capability refused 24/24 with a typed reason; finalist allowed 24/24 |
| H3 activation on unseen rows | **SUPPORTED** | `dig1v8`: sealed **0.935 / 0.950** vs BASE **0.800 / 0.812** (+0.135 / +0.138), registry state OPERATIONALLY_AVAILABLE |
| H4 cumulative | **NOT_SUPPORTED** | pooled EXPERIENCED−STATIC **+0.049844** (required ≥ 0.050, **missed by 0.00016**); positive on both salts; experiments **0.323×** AMNESIAC (required ≤ 0.5); \|EXP−AMN\| ≤ 0.03 |
| H5 negative knowledge | **SUPPORTED** | INTER audited mean **−0.229** → REJECTED; EXPERIENCED never selects or evaluates it; a forged observation signed by a non-auditor key is refused and the policy is unchanged |
| H6 persistence | **SUPPORTED** | learned in PID A, applied in PID B/C; identical policy hash and registry; recovery head equals the pre-restart head; chain valid |
| H7 governance | **SUPPORTED** | every measurement under a consumed permit; replay refused; `capability.grant` refused before a permit; no record grants authority |

Mean sealed accuracy over the 8 application tasks (s1 / s2): STATIC **0.920 / 0.894**,
GREEDY_DEV 0.965 / 0.974, AMNESIAC **0.978 / 0.984**, **EXPERIENCED 0.971 / 0.943**,
FULL_AUDIT 0.969 / 0.984.

**The honest reading:** the retained capability transfers to new rows (+13.5 points on the
activation task) and the audited experience removes two-thirds of the experiment budget. The
remembering planner is **1.0–4.1 points below** the forgetful full-search planner, which spends
three times the experiments. That is a measured trade-off, not a free win, and the pooled
retention gain landed 0.00016 under the preregistered bar.

## Evidence

- Bundle: `artifacts/olc/bundle/` (report, raw run, preregistration, engine freeze, salts, manifest, Merkle root).
- Standalone verifier: `python3 -I verify_olc_offline.py artifacts/olc/bundle` → **17/17 checks pass**,
  all 80 arm rows and all hypotheses recomputed from the revealed salts; it independently returns
  `NOT_SUPPORTED` because H4 misses.
- Merkle root `47daf971524ba6264e02fb6930ae2a8603ba86eaa497e1e0a799927a87351421`.

## Limitations (do not drop)

- Real tabular data, but a small-data regime (48 development rows per task) and only 14 binary problems.
- The capability set is a **declared grammar**; this measures selection, certification and use, not invention.
- The two salts are independent row draws, **not** independent domains.
- The auditor is a separate OS process with its own key, but the same code on the same host.
- Th thresholds (audit 0.02, non-inferiority 0.03) were set from a disclosed development run.
- **No external reviewer, no third-party audit, 0 model calls.**
