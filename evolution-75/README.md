# Evolution 75 — Cognitive Intelligence Breakthrough

**Status:** development branch `evolution-75`. No production DNS, Stripe, gateway, customer data, public site, credential or paid model call was changed. Evidence: `artifacts/e75/`; verifier: `scripts/evolution75/verify_e75_global.py`.

## Headline result

The E74 system solved installed-skill tasks but failed hard transfer. E75 replaces per-task templates with a **test-guided generalization engine**: it parses an unfamiliar module, observes failing assertions, and searches a grammar of generic edits (operators, bounds, guards, string/collection wrappers, deduplication) with tests as the oracle. A local model is an optional candidate source, never the authority.

| Condition | Result |
|---|---|
| E74 baseline on E75 held-out | **0/8 = 0.0** |
| Local model only (Qwen2.5-0.5B) | **1/8 = 0.125** |
| E75 test-guided generalizer | **8/8 = 1.0** |
| Frontier tasks outside the grammar | **1/4 = 0.25** |
| Skill acquisition transfer | before **False** → after **True** |
| Team / challenger independent acceptance | **8/8 / 8/8** |
| Security lab | **49/49 blocked** |
| Cross-host governed task | **True** on `root@45.76.169.191` |
| E75 missions | **5/5 completed; 5/5 bundles verified** |
| Gates | **{'BLOCKED': 4, 'FAIL': 0, 'PARTIAL': 4, 'PASS': 14}** |
| Score | **C+ overall (not A++++)** — A++++ **not** awarded |

## Honest correction of E74

E74 reported 0/5 hard transfer. The audit found the harness wrote `inventory.py` while the transfer tests imported `task`; that is a test-harness defect, not a transfer result. With the corrected harness the original E74 code passes **1/5** of the old transfer set (`retry_delay`) and fails 4/5. On E75's eight new held-out tasks it passes **0/8**. Historical E74 evidence is preserved, not rewritten.

## The loop

`OBSERVE → UNDERSTAND → HYPOTHESIZE → PLAN → AUTHORIZE → ACT → MEASURE → CRITIQUE → ADAPT → VERIFY`

The generalizer proposes patches; CAIN authorizes only the tool actions through signed grants and single-use tickets; a different specialist runs reference tests the generalizer never saw; evidence is signed and verified offline.

## Five missions

| Mission | State | Bundle verified | Replans | Solver attempts |
|---|---|---|---|---|
| failure_recovery | COMPLETED | True | 1 | 7 |
| multi_defect | COMPLETED | True | 0 | 98 |
| skill_acquisition | COMPLETED | True | 0 | 0 |
| unfamiliar_collection | COMPLETED | True | 0 | 13 |
| unfamiliar_string | COMPLETED | True | 0 | 25 |

## Run it

```bash
python3 -m pytest tests/test_e75_aos.py tests/test_e75_missions.py tests/test_e75_security.py -q
python3 scripts/evolution75/build_artifacts.py
python3 scripts/evolution75/build_bundle.py
python3 scripts/evolution75/verify_e75_global.py artifacts/e75/bundle --json
```

## Boundaries

This is **not AGI or general intelligence**. The 8/8 result is small, single-function repair on local fixtures. Frontier tasks fail 3/4. The local model solves 1/8 alone. Long-duration campaigns, remote providers and third-party audit remain blocked. The evidence key is self-generated.
