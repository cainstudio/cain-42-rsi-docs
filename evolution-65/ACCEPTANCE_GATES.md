# Acceptance Gates — Evolution 65

Generated from `artifacts/e65/gate_results.json` by `scripts/evolution65/build_evidence.py`. Every status is
derived from an executed check, a test-suite exit code, or an explicit BLOCKED/PARTIAL reason.

Counts: **60 PASS, 4 PARTIAL, 0 FAIL, 6 BLOCKED**  
Gates: 70  
Agentic 75 adapter probe: 74/75

| ID | Gate | Status | Evidence | Detail |
|---|---|---|---|---|
| G01 | E64 baseline reproduced | **PASS** | `artifacts/e64/gate_results.json` | {"BLOCKED": 2, "PARTIAL": 1, "PASS": 45} |
| G02 | Production code equals repository working tree | **PASS** | `systemd WorkingDirectory` | unchanged during E65 |
| G03 | E65 test suite | **PASS** | `artifacts/e65/test_results.json` | ============================= 20 passed in 23.29s ============================== |
| G04 | Combined E63/E64/E65 regression | **PASS** | `artifacts/e65/test_results.json` | ============================= 77 passed in 48.42s ============================== |
| G05 | Mission identity cannot change silently | **PASS** | `tests/test_e65_aos.py` | I1 |
| G06 | Explicit denial/cancel/expiry states | **PASS** | `tests/test_e65_aos.py` | I9/I15 |
| G07 | Completion requires evidence | **PASS** | `tests/test_e65_aos.py::test_evidence_v2_*` | completion gate |
| G08 | Resume after process restart | **PASS** | `artifacts/e65/longrun.json` |  |
| G09 | Checkpoint integrity | **PASS** | `tests/test_e64_aos.py::test_checkpoint_*` | digest |
| G10 | Worker leases and heartbeats | **PASS** | `tests/test_e65_aos.py::test_queue_*` |  |
| G11 | Duplicate task delivery suppressed | **PASS** | `artifacts/e65/longrun.json` | 2 duplicates |
| G12 | Retries exhausted enter dead-letter | **PASS** | `tests/test_e65_aos.py::test_queue_*` |  |
| G13 | Accelerated 720h lifecycle | **PASS** | `artifacts/e65/benchmark.json` | virtual clock |
| G14 | Accelerated 1000h lifecycle | **PASS** | `artifacts/e65/benchmark.json` | virtual clock |
| G15 | Accelerated 10000h lifecycle | **PASS** | `artifacts/e65/longrun.json` | 10003.6675 virtual hours |
| G16 | Actual elapsed-time short run | **PASS** | `artifacts/e65/longrun.json` | 6.02s actual |
| G17 | Actual 1-hour run | **BLOCKED** | `docs/evolution-65/LONG_HORIZON_RUNTIME.md` | not run for 1 elapsed hour |
| G18 | Actual 24-hour soak | **BLOCKED** | `docs/evolution-65/LONG_HORIZON_RUNTIME.md` | not run |
| G19 | Actual 72-hour soak | **BLOCKED** | `docs/evolution-65/LONG_HORIZON_RUNTIME.md` | not run |
| G20 | Actual 168-hour soak | **BLOCKED** | `docs/evolution-65/LONG_HORIZON_RUNTIME.md` | not run |
| G21 | Worker crash recovery | **PASS** | `artifacts/e65/longrun.json` |  |
| G22 | Authority revocation stops execution | **PASS** | `artifacts/e65/longrun.json` |  |
| G23 | Budget exhaustion stops execution | **PASS** | `artifacts/e65/longrun.json` |  |
| G24 | Expired mission lease stops execution | **PASS** | `tests/test_e65_aos.py::test_expired_mission_lease_*` |  |
| G25 | Intent reconciliation prevents re-execution | **PASS** | `tests/test_e64_aos.py::test_runtime_does_not_rerun_*` |  |
| G26 | No duplicate durable effects | **PASS** | `artifacts/e65/longrun.json` |  |
| G27 | Plan versioning and history | **PASS** | `tests/test_e65_aos.py::test_plan_versions_*` |  |
| G28 | Contract amendment requires external approver | **PASS** | `tests/test_e65_aos.py::test_contract_amendment_*` |  |
| G29 | Goal drift detection | **PASS** | `artifacts/e65/benchmark.json` | {"schema": "cain65.drift.bench.v1", "samples": 7, "drift_samples": 4, "legit_samples": 3, "drift_detected": 4, "false_positive": 0, "detection_rate":  |
| G30 | Intelligence separates observed/hypothesis/verified | **PASS** | `tests/test_e65_aos.py::test_intelligence_*` |  |
| G31 | Twelve memory layers | **PASS** | `tests/test_e65_aos.py::test_memory_layers_*` |  |
| G32 | Memory encryption at rest | **PASS** | `tests/test_e64_aos.py::test_encryption_*` |  |
| G33 | Memory relevance explanation | **PASS** | `tests/test_e65_aos.py::test_memory_layers_*` |  |
| G34 | Consolidation preserves sources and evidence refs | **PASS** | `tests/test_e65_aos.py::test_memory_layers_*` |  |
| G35 | Memory poisoning quarantined | **PASS** | `artifacts/e65/lab.json` | E65-30 |
| G36 | Tenant isolation (memory and ClawX) | **PASS** | `tests/test_e65_aos.py` | I19/E65-19 |
| G37 | Agentic 75 adapter inventory | **PASS** | `artifacts/e65/capabilities.json` | 74/75 |
| G38 | CAIN-A75-002 gap investigated | **PASS** | `docs/evolution-65/CAPABILITY_COMPOSITION.md` | no review/attest |
| G39 | Composition validates cycles and eligibility | **PASS** | `tests/test_e63_aos.py::test_composition_*` |  |
| G40 | Delegation attenuation | **PASS** | `artifacts/e65/lab.json` | E63-A19/A20 |
| G41 | Per-child operation authorization | **PARTIAL** | `docs/evolution-65/SPECIALIST_SWARMS.md` | envelope only |
| G42 | Independent verification for high-risk work | **PARTIAL** | `docs/evolution-65/SPECIALIST_SWARMS.md` | not enforced |
| G43 | Model failure, timeout, fallback, cost (mock) | **PASS** | `tests/test_e65_aos.py` | E65-27/28 |
| G44 | Real model provider | **BLOCKED** | `docs/evolution-65/MULTI_MODEL.md` | no credentials |
| G45 | Proactive scheduler disabled by default | **PASS** | `tests/test_e65_aos.py::test_proactive_*` |  |
| G46 | Scheduler occurrence deduplication | **PASS** | `artifacts/e65/lab.json` | E65-33 |
| G47 | Skill deployment requires independent human | **PASS** | `tests/test_e64_aos.py::test_skill_deploy_*` |  |
| G48 | Skill cannot expand permissions | **PASS** | `artifacts/e65/lab.json` | E65-13 |
| G49 | Production authority requires an E62 gate | **PASS** | `tests/test_e65_aos.py::test_production_authority_*` |  |
| G50 | Production mission refused without gate | **PASS** | `tests/test_e65_aos.py::test_production_authority_*` |  |
| G51 | End-to-end E62 identity gate | **PARTIAL** | `docs/evolution-65/IDENTITY_AND_AUTHORITY.md` | gate double only |
| G52 | ClawX event chain and tamper detection | **PASS** | `tests/test_e65_aos.py::test_clawx_*` |  |
| G53 | ClawX authenticated ingestion | **PASS** | `tests/test_e65_aos.py::test_clawx_http_*` |  |
| G54 | ClawX filters and pagination | **PASS** | `tests/test_e65_aos.py::test_clawx_http_*` |  |
| G55 | ClawX tenant isolation | **PASS** | `tests/test_e65_aos.py::test_clawx_http_*` |  |
| G56 | ClawX display cannot grant authority | **PASS** | `tests/test_e65_aos.py` | I17 |
| G57 | Evidence bundle v2 verifies offline | **PASS** | `artifacts/e65/demo-bundle` |  |
| G58 | Evidence tamper and omission detected | **PASS** | `artifacts/e65/lab.json` | E65-22/23 |
| G59 | Completion determination distinguishes terminal states | **PASS** | `artifacts/e65/demo_mission.json` |  |
| G60 | Off-host evidence anchoring | **BLOCKED** | `docs/evolution-65/OFF_HOST_ANCHORING.md` | no authorized destination |
| G61 | At least 50 adversarial/failure scenarios | **PASS** | `artifacts/e65/lab.json` | 68/68 |
| G62 | Twenty formal invariants | **PASS** | `artifacts/e65/invariants.json` | {"I10": true, "I12": true, "I15": true, "I17": true} |
| G63 | Benchmark reproducibility | **PASS** | `artifacts/e65/benchmark.json` |  |
| G64 | Verified backup and restore | **PASS** | `tests/test_e64_aos.py::test_backup_*` |  |
| G65 | Offsite source replication verified | **PASS** | `artifacts/e65/replication.json` | root@45.76.169.191 |
| G66 | No production deployment in E65 | **PASS** | `docs/evolution-65/FINAL_REPORT.md` | not deployed |
| G67 | Public truth consistency | **PASS** | `docs/evolution-65/LIMITATIONS_AND_UNVERIFIED_CLAIMS.md` | not published |
| G68 | No new secrets in repository | **PASS** | `scripts/evolution65/build_evidence.py` |  |
| G69 | Sandbox isolation (E64) | **PASS** | `artifacts/e64/sandbox_probes.json` | host read/network/repo write blocked |
| G70 | Production performance/latency | **PARTIAL** | `docs/evolution-65/BENCHMARKS.md` | no production benchmark |

## Status rules

- **PASS**: the check ran and met its expected result.
- **PARTIAL**: a real subset works and a named part does not (G41, G42, G51, G70).
- **BLOCKED**: cannot be executed here for a stated reason (G17–G20 actual durations, G44 provider, G60 off-host anchor).
- **FAIL**: executed and failed. None.

## Raw artifacts

| File | Contents |
|---|---|
| `artifacts/e65/test_results.json` | pytest suites |
| `artifacts/e65/longrun.json` | accelerated + actual runs, revocation/budget stops |
| `artifacts/e65/invariants.json` | 20 invariants + Z3 |
| `artifacts/e65/lab.json` | 68 scenarios |
| `artifacts/e65/benchmark.json` | 240-run comparison, duration matrix, drift |
| `artifacts/e65/capabilities.json` | 75 manifests + adapter probe |
| `artifacts/e65/demo-bundle/` | real engine mission + offline verifier |
| `artifacts/e65/replication.json` | push, clone, bundle evidence |

## Reproduce

```bash
python3 scripts/evolution65/build_evidence.py
python3 -c "import json;print(json.load(open('artifacts/e65/gate_results.json'))['counts'])"
```
