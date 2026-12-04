# ACX — final report

**Status:** AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL  
**Verdict:** `SURFACE_INVARIANT_CAPABILITY_SUPPORTED`  
**Capability:** `acx.surface_invariant_causal_reading` — **TRANSFER-TESTED** in the local registry  
**Seal:** OMEGA-000000880 ALLOWED · Merkle `c3c6f39a2b724827f0dbc17ea76bf39f0f69afea4c44741e6ba469f5683fe06e`  
**Bundle:** https://clawx.click/evidence/acx-surface-invariant-2026-11-29/

## The gap
The E161 symbolic Pearl-3-rung solver is a fixed rule engine. On CLADDER v1 it scores **0.897** on the original wording. After meaning-preserving changes (shuffled independent facts, `%` → `percent`, and a synonym vocabulary) it falls to **0.588** on the combined family. The causal reasoning did not fail; the surface parser did.

## The acquired capability
A composable normalisation layer:
1. canonicalise two disjoint synonym vocabularies;
2. canonicalise percent notation;
3. reorder probability facts by condition signature (number of conditions, polarity, joint outcome);
4. leave the symbolic solver unchanged.

## Confirmatory results (fresh salts; story-level holdout)
| family | BASE primary | FULL primary | BASE replication | FULL replication |
|---|---:|---:|---:|---:|
| original | 0.897059 | 0.897059 | 0.891489 | 0.884397 |
| order | 0.668137 | 0.872059 | 0.666312 | 0.871277 |
| percent | 0.622059 | 0.897059 | 0.620567 | 0.891489 |
| synonym_a | 0.700980 | 0.897059 | 0.704965 | 0.891489 |
| combo_a | 0.587745 | 0.873529 | 0.587234 | 0.875532 |
| unseen_b | 0.579412 | 0.880882 | 0.578723 | 0.870922 |

- H1 base fragility, H2 reorder gain, H3 recovery, H4 retention, H5 composition, H6 held-out transfer, H7 learned policy, H9 replication and H10 no-leakage: **SUPPORTED**.
- **H8 is a published negative:** a per-query-type, generation-2 acquisition policy overfits the development query-type distribution and loses **5.2 points** on the held-out synonym family. It is not the promoted mechanism and is not RSI.
- Headline paired test (primary, combo): FULL vs BASE lost 739, gained 144; exact McNemar p = 4.97e-97. Replication lost 1008, gained 195; p = 1.84e-132.

## Operational activation
`scripts/evolution_acx/activation_acx.py` reads the persistent registry, selects the capability only in `VERIFIED/COMPOSABLE/TRANSFER-TESTED`, applies it, and records an input/transformed hash per task. On 240 held-out `unseen_b` tasks:
- baseline **144/240** (0.600)
- capability **192/240** (0.800)
- selected **240/240**
This demonstrates retrieval and application. It does **not** demonstrate automatic policy revision from the outcome; the experience record is written but not yet consumed by an automatic update.

## Evidence integrity
- 17/17 standalone checks from a clean copy.
- 7/7 tamper cases rejected (verdict, row bit, hypothesis, registry state, trace, salt commitment, signature).
- 0 model calls, $0 API.
- Public page, snapshot, claim, homepage block, bundle and seal checked on cainstudio.online, mcpgate.online, clawx.click and the Hugging Face Space: **4/4**.

## Deviations
- **D1:** v1 specified H2 on `combo_a`; REORDER alone cannot fix a family that also changes vocabulary. v1 is preserved under `artifacts/acx/v1`, reported PARTIAL_OR_NEGATIVE, and the corrected H2 was preregistered as a fresh-salt v2. No normaliser or scoring code changed.
- **D2:** H8 remains a negative.
- **D3:** the row export was extended with the salt after the run; it changes no measurement or verdict. The report's code hash for `run.py` predates that export-only change.

## Limits (do not omit)
- CLADDER is public; the solver is symbolic and no weights are trained, but benchmark familiarity cannot be excluded.
- The synonym map is finite, hand-specified, and covers two families; this is not general language understanding.
- Nine-fact multi-mediator questions are left unreordered.
- Two salts share one host and one dataset family; no external reviewer.
- The per-query-type meta-policy failed.
- Operational activation is a 240-task replay, not a customer deployment and not an automatic learning loop.
- The registry promotion and evidence key are self-generated; they prove integrity, not external identity or third-party validation.

## Files
- `cain/acx/{__init__,normalizer,dataset,capabilities,run,operational,verify_acx_offline}.py`
- `scripts/evolution_acx/{freeze_acx,activation_acx,finalize_acx,tamper_acx,publish_acx,push_hf_acx,verify_public_acx}.py`
- `tests/test_acx.py` (5 pass)
- `artifacts/acx/` (v1, v2, report, rows, registry, trace, experience, tamper, public check)
- `clawx-site/evidence/acx-surface-invariant-2026-11-29/`

## Next bottleneck
The capability is verified and operationally selected, but the experience is not yet used to change the next acquisition policy. The next experiment is a **closed feedback loop**: let the 240-task outcome update a policy that chooses the next capability candidate, and test whether that update improves acquisition on a fresh task family under an equal budget.


## Public experience (2026-11-29)
- `/acx.html` — summary and sealed record.
- `/acx-live.html` — four interactive views: recorded raw→normalised transform, per-family chart, 240-task replay slider, and seal/bundle verifier.
- `/acx-evidence.html` — every hypothesis, per-family table, the H8 negative and limits.
- `/acx-ticker.css` / `/acx-ticker.js` and the canonical slow `cain-pulse` ticker at the top of the homepages; every item links to an ACX evidence page.
- The changelog block is at the top of all nine changelog pages (three sites + HF).
- The canonical AGI–RSI feed (`/agi-rsi-portal.json`) and its head already carry ACX as the newest sealed record; the homepage portal block shows it.
- Public check: 4/4 surfaces for page, snapshot, live page, evidence page, homepage block and ticker link; 17/17 offline checks; 7/7 tamper rejected.
