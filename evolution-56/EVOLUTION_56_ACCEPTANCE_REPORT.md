# Evolution 56 — acceptance report

_Generated from `artifacts/evolution-56/report.json` (run started 2026-11-12T18:34:04Z, git `b6cfd0c4e9`, 536.9 s). Re-generate: `python3 -m cain.assurance.e56.cli cycle && python3 scripts/evolution56/build_reports.py`._

Gates: **24 PASS, 0 FAIL, 1 BLOCKED** of 25.
Assurance overall: **ASSURED_WITH_GAPS**. Status: **PRE-PRODUCTION**.

| Gate | Title | Status | Evidence |
|---|---|---|---|
| G1 | Complete forensic baseline | **PASS** | baseline suites 52/52 |
| G2 | Continuous assurance engine executes | **PASS** | overall=ASSURED_WITH_GAPS; {'PASS_WITH_WEAKNESSES': 2, 'PASS': 11, 'UNKNOWN': 1} |
| G3 | Critical invariants formally modeled | **PASS** | 9 Z3 models, 48 states |
| G4 | Formal models have executable results | **PASS** | 9/9 proved, 4/4 controls bite |
| G5 | Implementation-level tests validate invariants | **PASS** | correspondence {'capability': 259, 'delegation': 100, 'federation': 100}, mismatches 0 |
| G6 | Weakness discovery reproducible findings | **PASS** | 0 open probe findings; historical replay reproduced 3/3 fixed findings on pre-fix code from git; 22 findings total |
| G7 | Proposals carry traceable evidence | **PASS** | 15 open proposals; 3/3 remediation templates verified in isolation against pre-fix code (replay); none merged |
| G8 | Autonomous proposals cannot approve themselves | **PASS** | 16/16 drills refused |
| G9 | Security-sensitive changes need explicit approval | **PASS** | approvals bound to digest; control path allowed |
| G10 | Proof-carrying change manifests generated | **PASS** | 8 manifests built |
| G11 | Release artifacts have verifiable provenance | **PASS** | in-toto subject bound; same-host rebuild match (not independent; no SLSA level claimed) |
| G12 | Security kernel protections tested | **PASS** | 11 kernel files pinned; forbidden operations refused |
| G13 | Failed verification prevents promotion | **PASS** | unapproved, tampered, swapped and fail-open releases never started |
| G14 | Rollback tested against staged deployments | **PASS** | local staged deployment (real processes); not production |
| G15 | Rollback cannot restore revoked authority | **PASS** | {"prod-0": "DENY", "prod-1": "DENY", "prod-2": "DENY"} |
| G16 | Recovery bounded and auditable | **PASS** | 9 scenarios; restart counted only when probes pass |
| G17 | Simulation scenarios reproducible | **PASS** | SIMULATED: 73/73 attacks blocked |
| G18 | Historical failures become regression tests | **PASS** | 10 held, 0 known open |
| G19 | Policy changes undergo impact analysis | **PASS** | 46 decisions change on widening |
| G20 | Independent assurance reports verifiable | **BLOCKED** | report signed + E52-logged + witnessed, but the only witness is CAIN-operated: INTERNALLY_VERIFIED |
| G21 | Cross-framework tests pass for claimed integrations | **PASS** | {'SHAPE_ONLY': 6, 'TESTED_PASS': 4, 'NOT_TESTED': 2}; failing: []; frameworks not installed -> SHAPE_ONLY |
| G22 | Performance overhead measured | **PASS** | see PERFORMANCE_BENCHMARKS.md |
| G23 | Open-source tools work without paid infra | **PASS** | {"verify_change_manifest --help": true, "auditor-kit cain_evidence_verify (E52 samples)": true, "verify_assurance_public present": true} |
| G24 | Claims distinguish internal/simulated/independent | **PASS** | labels enforced by verify_public |
| G25 | Limitations and blockers documented | **PASS** | limitations doc |

## Assurance domains

| Domain | Status |
|---|---|
| adapter_integrity | PASS |
| agent_identity_integrity | PASS |
| capability_authority_boundaries | PASS |
| cryptographic_key_configuration | PASS_WITH_WEAKNESSES |
| deployment_configuration | PASS |
| evidence_ledger_integrity | PASS |
| federation_trust | PASS |
| governance_policy_integrity | PASS |
| mcpgate_enforcement_integrity | PASS |
| pbft_consensus_behavior | UNKNOWN |
| protocol_compatibility | PASS |
| release_integrity | PASS |
| security_test_coverage | PASS |
| supply_chain_integrity | PASS_WITH_WEAKNESSES |

Formal: Z3 9/9 proved; negative controls 4/4 found their planted bug; model check PROVED_TO_DEPTH (48 states); TLC {"INCONCLUSIVE_TIMEOUT": 4, "PASS": 5}; correspondence AGREES over {"capability": 259, "delegation": 100, "federation": 100}.
Baseline regression: 52/52 passed.

See `EVOLUTION_56_FINAL_GRADING` section in `EVOLUTION_56_LIMITATIONS.md` for grades and remaining work.
