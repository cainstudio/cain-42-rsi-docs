# CII — Cumulative Intelligence Index

**OMEGA-000000876 ALLOWED** · Merkle `da791d6e71ded7f3110af1dd7571cd67223202b5d6066b0ae7a53a4b0c89d9a4`
· **AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

The first machine-readable layer that makes CAIN-42's own sealed corpus cumulative rather than
a pile of isolated results: one canonical index, one reproducible baseline, one evidence-derived
capability registry, measured composition and transfer coverage, and one reconciled view of the
four public surfaces.

## Verdict

```
CUMULATIVE_INFRASTRUCTURE_VERIFIED_SCIENCE_PARTIAL
```

- **Infrastructure: verified.** The record is now canonical, conflict-preserving and re-checkable.
- **Science of compounding: not established.** Zero supported second-order generation effects exist
  in the mapped corpus, so no recursive-self-improvement claim is made.

## Hypotheses (frozen before the audit, `CII_PREREGISTRATION.json` sha256 `0dab7684…`)

| # | hypothesis | verdict | measurement |
|---|---|---|---|
| H1 | canonical index complete | **SUPPORTED** | 542 rows, 542 unique ids, every row has ≥1 source |
| H2 | seal-index integrity | **SUPPORTED** | 499/502 numbered seals resolve with matching root (99.4%); 0 root mismatches |
| H3 | surface convergence | **SUPPORTED** | 434/435 shared snapshots agree; zero verdict disagreements (1% skew tolerance frozen before the run) |
| H3s | strict zero disagreements (secondary, non-gating) | **NOT_SUPPORTED** | 1 disagreement — `e204` serves seal 154 on one root and 155 on another |
| H4 | protected baseline reproduces | **SUPPORTED** | **16/16** core bundles re-certified from clean copies by their own auditors |
| H5 | capability verified | **SUPPORTED** | **8/16** capability classes VERIFIED or better |
| H6 | composition coverage | **SUPPORTED** | **14/28 (50%)** of verified-capability pairs measured with an equal-resource control |
| H7 | transfer coverage | **SUPPORTED** | 3/8 (37.5%) of verified capabilities have a supported out-of-domain transfer test |
| H8 | second-order compounding | **NOT_SUPPORTED** | **0** supported second-order generation effects |

## What the registry actually says (no rounding up)

| state | count | capabilities |
|---|---|---|
| TRANSFER_TESTED | 3 | C08 memory · C09 transfer · C10 collective |
| COMPOSABLE | 4 | C07 autonomous research · C12 calibration · C14 security/authorization · C15 research efficiency |
| REUSABLE | 1 | C03 scientific reasoning |
| EXPERIMENTAL | 3 | C01 general problem solving · C11 continual learning · C16 cost efficiency |
| **PROPOSED (no sealed instantiation in scope)** | **5** | **C02 mathematics · C04 causal inference · C05 long-horizon planning · C06 software engineering · C13 tool use** |

The five PROPOSED classes are the honest gap. The repository *contains* mathematics and software
results (E175) and causal work (E109), but their snapshots predate the normalized verdict schema, so
the canonical index cannot state their claim status uniformly and the registry refuses to credit them.
That is a **schema-drift finding**, not a claim that the work does not exist. Fixing it is the next
concrete engineering step and is listed under next actions.

## Composition: what "50%" does and does not mean

14 of 28 pairs among the 8 verified capabilities were exercised in one SUPPORTED study that declares
a composition arm **and** an equal-resource control. Co-listing is necessary, not sufficient: the
registry never promotes a pair on co-listing alone, and no claim is made that each pair's interaction
is positive. The pairs are enumerated with their studies in `COMPOSITION_MATRIX.json`.

## The central question, answered at corpus scale

> Can CAIN develop a persistent mechanism that discovers, verifies, combines, transfers and improves
> its own capabilities, with each generation better at discovering further improvements?

**Partly.** Verified: the record is canonical and reproducible; capabilities can be classified from
evidence; composition is exercised against equal-resource controls; three capabilities survive a
domain change. Not verified: **the improver does not demonstrably improve the improver.** Zero
supported second-order effects means the compounding loop is *architecturally present and
scientifically unproven*. `AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL` stands.

## Evidence

| item | value |
|---|---|
| seal | **OMEGA-000000876 ALLOWED** (875 DENIED: `.pem` filename tripped the public-exposure guard; rebuilt as JSON, re-sealed) |
| merkle | `da791d6e71ded7f3110af1dd7571cd67223202b5d6066b0ae7a53a4b0c89d9a4` |
| bundle | https://clawx.click/evidence/cii-cumulative-intelligence-index-2026-11-29/ |
| page | https://cainstudio.online/cii.html · mcpgate.online/cii.html · clawx.click/cii.html · HF Space |
| verifier | `verify_cii_offline.py` — **36/36** checks, 0 CAIN imports, passes from a clean copy |
| tamper | **11/11** rejected, including edits re-signed with the study key |
| model calls / spend | **0 / $0** |
| core re-certification | 16/16 exit 0; e.g. osch 652/652, gmr 41/41, cmj 247/247 |

## Files

- `cain/cumulative_intelligence/` — `taxonomy.py`, `CAPABILITY_MAP.json` (frozen 16 core + 19 extended),
  `corpus.py`, `registry.py`, `composition.py`, `reconcile.py`, `run.py`, `verify_cii_offline.py`
- `scripts/evolution_cii/` — `freeze_cii.py`, `finalize_cii.py`, `tamper_cii.py`, `publish_cii.py`, `push_hf_cii.py`
- `tests/test_cii.py` — 4 tests (4 pass)
- `artifacts/cii/` — run report, canonical index (542 rows), protected baseline, registry, composition
  matrix, reconciliation, surface comparisons, preregistration + freeze, limits, bundle

## Reproduction

```bash
python3 scripts/evolution_cii/freeze_cii.py            # preregistration (already frozen)
python3 -m cain.cumulative_intelligence.run            # deterministic audit, ~10 min, no network
python3 scripts/evolution_cii/finalize_cii.py          # bundle + manifest + merkle + verifier
python3 scripts/evolution_cii/tamper_cii.py            # 11/11 must be rejected
python3 -I artifacts/cii/bundle/verify_cii_offline.py artifacts/cii/bundle   # 36/36
```

## Known limitations (also in `CII_LIMITATIONS.md`)

- **Record-level**: core bundles are re-certified by their own auditors; the science is not recomputed.
- **The mapping is a frozen human claim** (`CAPABILITY_MAP.json` sha256 `a7dfe337…`), published so it can be contested.
- **Coverage is a floor**: unparsed or unsealed records are never credited; five classes therefore read PROPOSED.
- 112 canonical rows have no local bundle (published seal/snapshot only).
- The seal index is a cache written by concurrent publishers; absences and renumbering are preserved, never repaired.
- cainstudio.online and mcpgate.online share one document root; the HF mirror is 19 snapshots behind.
- **No external reviewer** has reviewed this or any cited study.

## Security implications

No authority is created. The registry records capability evidence; it grants none. Every cited bundle
still refuses authority from memory, and this study adds no executor. The publication set contains
metadata and verifiers only — no engine source — and the public-exposure guard passed after the
`.pem` fix. Nothing was deployed to production, no model was called, no spend occurred.

## Next actions (dependency order)

1. **Normalize legacy snapshots** (e175, e109, and the pre-schema line) so mathematics, causal
   inference and software engineering can enter the registry on evidence instead of staying PROPOSED.
2. **Close the operational loop**: a capability-aware planner that reads `CAPABILITY_REGISTRY.json`,
   selects only VERIFIED+ capabilities, and emits an invocation trace — registry ≠ operational use.
3. **Second-order programme**: a preregistered, matched-budget, multi-lineage test of an improved
   improver, because H8 is the one gate that blocks the science claim.
