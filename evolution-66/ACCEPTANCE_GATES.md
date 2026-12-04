# Acceptance Gates — Evolution 66

Generated from `artifacts/e66/gate_results.json` by `scripts/evolution66/build_evidence.py`. Every status is
derived from an executed check, a test-suite exit code, or an explicit BLOCKED/PARTIAL reason.

Counts: **83 PASS, 3 PARTIAL, 0 FAIL, 6 BLOCKED**  
Gates: 92  
Adapter probe: 74/75

| ID | Requirement | Status | Evidence | Actual / detail |
|---|---|---|---|---|
| G01 | E65 baseline reproduced | **PASS** | `artifacts/e65/gate_results.json` | {"BLOCKED": 6, "PARTIAL": 4, "PASS": 60} |
| G02 | E65 commit present in history | **PASS** | `git` | 23544989 |
| G03 | E66 test suite | **PASS** | `artifacts/e66/test_results.json` | ============================= 18 passed in 15.38s ============================== |
| G04 | E63/E64/E65/E66 regression | **PASS** | `artifacts/e66/test_results.json` | ======================== 95 passed in 62.63s (0:01:02) ========================= |
| G05 | E62 alternate-client suite preserved | **PASS** | `artifacts/e66/test_results.json` | ================= 47 passed, 101 warnings in 72.13s (0:01:12) ================== |
| G06 | E61 identity suite preserved | **PASS** | `artifacts/e66/test_results.json` | ============================== 35 passed in 5.25s ============================== |
| G07 | Causal authority suite preserved | **PASS** | `artifacts/e66/test_results.json` | ============================== 25 passed in 7.15s ============================== |
| G08 | Hierarchical decomposition | **PASS** | `tests/test_e66_aos.py::test_graph_*` | strategic/subgoal/milestone/task |
| G09 | Dependency graph cycle detection | **PASS** | `tests/test_e66_aos.py::test_graph_refuses_*` |  |
| G10 | Critical path analysis | **PASS** | `artifacts/e66/benchmark.json` | {'nodes': 402, 'order_len': 402, 'critical_path_nodes': 402, 'critical_path_s': 1600.0, 'planning_ms': 3.42, 'completion_pct': 0.0, 'note': 'synthetic |
| G11 | Dependency invalidation propagates | **PASS** | `tests/test_e66_aos.py::test_graph_*` |  |
| G12 | Completion requires verified nodes | **PASS** | `tests/test_e66_aos.py::test_completion_*` |  |
| G13 | Plan versioning | **PASS** | `tests/test_e65_aos.py::test_plan_versions_*` |  |
| G14 | Contract amendment requires external approver | **PASS** | `tests/test_e65_aos.py::test_contract_amendment_*` |  |
| G15 | Goal drift detection | **PASS** | `artifacts/e66/benchmark.json` | {"schema": "cain65.drift.bench.v1", "samples": 7, "drift_samples": 4, "legit_samples": 3, "drift_detected": 4, "false_positive": 0, "detection_rate":  |
| G16 | Explicit denial/cancel/suspend states | **PASS** | `tests/test_e64_aos.py` | E64 states |
| G17 | Child worker has distinct identity | **PASS** | `tests/test_e66_aos.py::test_child_*` |  |
| G18 | Delegation attenuation | **PASS** | `tests/test_e66_aos.py::test_child_grant_*` |  |
| G19 | Per-child operation authorization | **PASS** | `tests/test_e66_aos.py::test_child_grant_*` |  |
| G20 | Child operation budget | **PASS** | `tests/test_e66_aos.py::test_child_grant_*` |  |
| G21 | Child grant expiry | **PASS** | `tests/test_e66_aos.py::test_child_grant_*` |  |
| G22 | Child replay refused | **PASS** | `tests/test_e66_aos.py::test_child_grant_*` |  |
| G23 | Child revocation | **PASS** | `tests/test_e66_aos.py::test_child_grant_*` |  |
| G24 | Worker concurrency bound | **PASS** | `tests/test_e66_aos.py::test_worker_*` |  |
| G25 | Worker replacement | **PASS** | `tests/test_e66_aos.py::test_worker_*` |  |
| G26 | Duplicate independent output flagged | **PASS** | `tests/test_e66_aos.py::test_worker_*` |  |
| G27 | Conflicting results flagged | **PASS** | `tests/test_e66_aos.py::test_worker_*` |  |
| G28 | Deterministic aggregation refuses conflict | **PASS** | `tests/test_e66_aos.py::test_worker_*` |  |
| G29 | Risk classification tiers | **PASS** | `tests/test_e66_aos.py::test_risk_*` |  |
| G30 | High-risk human approval | **PASS** | `tests/test_e66_aos.py::test_risk_*` |  |
| G31 | Independent verification required | **PASS** | `tests/test_e66_aos.py::test_risk_*` |  |
| G32 | Self-verification refused | **PASS** | `tests/test_e66_aos.py::test_risk_*` |  |
| G33 | Missing verification blocks completion | **PASS** | `tests/test_e66_aos.py::test_risk_*` |  |
| G34 | Provider adapter over real HTTP | **PASS** | `artifacts/e66/benchmark.json` | LOCAL_HTTP_TEST |
| G35 | Structured output validation | **PASS** | `tests/test_e66_aos.py::test_http_provider_*` |  |
| G36 | Provider auth failure fails closed | **PASS** | `tests/test_e66_aos.py::test_provider_auth_*` |  |
| G37 | Rate-limit handling | **PASS** | `tests/test_e66_aos.py::test_provider_auth_*` |  |
| G38 | Credentials never exposed | **PASS** | `tests/test_e66_aos.py::test_provider_*` | metadata/error redaction |
| G39 | No silent mock substitution | **PASS** | `tests/test_e66_aos.py::test_no_provider_*` |  |
| G40 | Real model provider integration | **BLOCKED** | `docs/evolution-66/PROVIDER_INTEGRATION.md` | no provider credentials/endpoint |
| G41 | Provider health tracking | **PASS** | `cain/aos/providers.py` | failures/last_ok |
| G42 | Token and cost accounting | **PASS** | `cain/aos/providers.py` | usage totals |
| G43 | Memory provenance and integrity | **PASS** | `tests/test_e65_aos.py` | E65 memory |
| G44 | Memory encryption at rest | **PASS** | `tests/test_e64_aos.py::test_encryption_*` |  |
| G45 | Memory cannot grant authority | **PASS** | `tests/test_e65_aos.py` | I2 |
| G46 | Consolidation preserves evidence refs | **PASS** | `tests/test_e65_aos.py` |  |
| G47 | Recovery reconciliation | **PASS** | `tests/test_e64_aos.py::test_reconcile_*` |  |
| G48 | Duplicate effects zero on long run | **PASS** | `artifacts/e66/longrun.json` |  |
| G49 | Lease expiry stops execution | **PASS** | `tests/test_e65_aos.py::test_expired_mission_lease_*` |  |
| G50 | Authority revocation stops run | **PASS** | `artifacts/e65/longrun.json` | E65 |
| G51 | Budget exhaustion stops run | **PASS** | `artifacts/e65/longrun.json` | E65 |
| G52 | Actual elapsed short run | **PASS** | `artifacts/e66/longrun.json` | 6.02s |
| G53 | Accelerated 720h lifecycle | **PASS** | `artifacts/e66/benchmark.json` | virtual |
| G54 | Accelerated 1000h lifecycle | **PASS** | `artifacts/e66/benchmark.json` | virtual |
| G55 | Accelerated 10000h lifecycle | **PASS** | `artifacts/e66/benchmark.json` | virtual |
| G56 | Actual 1h run | **BLOCKED** | `docs/evolution-66/LONG_DURATION_TESTING.md` | not run |
| G57 | Actual 24h soak | **BLOCKED** | `docs/evolution-66/LONG_DURATION_TESTING.md` | not run |
| G58 | Actual 72h soak | **BLOCKED** | `docs/evolution-66/LONG_DURATION_TESTING.md` | not run |
| G59 | Actual 168h soak | **BLOCKED** | `docs/evolution-66/LONG_DURATION_TESTING.md` | not run |
| G60 | Production authority requires E62 gate | **PASS** | `tests/test_e65_aos.py::test_production_authority_*` |  |
| G61 | Production mission refused without gate | **PASS** | `tests/test_e65_aos.py::test_production_authority_*` |  |
| G62 | Real issuer registry exercised end-to-end | **PARTIAL** | `docs/evolution-66/IDENTITY_ENFORCEMENT.md` | structural only |
| G63 | Every child operation identity-bound | **PASS** | `tests/test_e66_aos.py::test_child_grant_*` |  |
| G64 | ClawX authenticated ingestion | **PASS** | `tests/test_e66_aos.py::test_clawx_*` |  |
| G65 | ClawX role-based tokens | **PASS** | `tests/test_e66_aos.py::test_clawx_*` |  |
| G66 | ClawX tenant isolation | **PASS** | `tests/test_e65_aos.py::test_clawx_http_*` |  |
| G67 | ClawX command center sections | **PASS** | `tests/test_e66_aos.py::test_clawx_*` |  |
| G68 | ClawX live refresh and reconnect | **PARTIAL** | `clawx-site/missions.js` | implemented; not load-tested |
| G69 | ClawX demo clearly labelled | **PASS** | `tests/test_e66_aos.py::test_clawx_*` |  |
| G70 | ClawX production bridge disabled | **PASS** | `clawx-site/server.py` | tokens unset in production |
| G71 | Evidence bundle v3 verification | **PASS** | `artifacts/e66/demo-bundle` | ['RESULT: VERIFIED'] |
| G72 | Evidence tamper detection | **PASS** | `tests/test_e66_aos.py::test_evidence_v3_*` |  |
| G73 | Completion determination | **PASS** | `artifacts/e66/demo_mission.json` |  |
| G74 | Offline verifier imports no runtime | **PASS** | `scripts/evolution66/verify_e66_offline.py` | stdlib + shipped v2 verifier |
| G75 | Off-host anchoring | **BLOCKED** | `docs/evolution-65/OFF_HOST_ANCHORING.md` | no authorized destination |
| G76 | Agentic 75 inventory | **PASS** | `artifacts/e66/capabilities.json` | 74/75 |
| G77 | CAIN-A75-002 gap documented | **PASS** | `docs/evolution-66/AGENTIC_75_INVENTORY.md` |  |
| G78 | At least 100 adversarial/failure scenarios | **PASS** | `artifacts/e66/lab.json` | 100/100 |
| G79 | At least 25 formal invariants | **PASS** | `artifacts/e66/invariants.json` | 26/26 |
| G80 | Z3 lemmas | **PASS** | `artifacts/e66/invariants.json` |  |
| G81 | 240-run benchmark reproduced | **PASS** | `artifacts/e66/benchmark.json` |  |
| G82 | Fair baseline comparison | **PASS** | `artifacts/e66/benchmark.json` | same harness/variants |
| G83 | Specialist throughput benchmark | **PASS** | `artifacts/e66/benchmark.json` | 2876.3 |
| G84 | Supervisor disabled by default | **PASS** | `tests/test_e66_aos.py::test_supervisor_*` |  |
| G85 | Supervisor requires external authorizer | **PASS** | `tests/test_e66_aos.py::test_supervisor_*` |  |
| G86 | No production deployment in E66 | **PASS** | `docs/evolution-66/FINAL_REPORT.md` |  |
| G87 | Source replication verified | **PASS** | `artifacts/e66/replication.json` | root@45.76.169.191 |
| G88 | No new secrets in repository | **PASS** | `scripts/evolution66/build_evidence.py` |  |
| G89 | Backup and restore preserved | **PASS** | `tests/test_e64_aos.py::test_backup_*` |  |
| G90 | Deployment plan documented | **PASS** | `docs/evolution-66/DEPLOYMENT_READINESS.md` |  |
| G91 | Migration and rollback documented | **PASS** | `docs/evolution-66/MIGRATION_AND_ROLLBACK.md` |  |
| G92 | Production performance | **PARTIAL** | `docs/evolution-66/BENCHMARK_RESULTS.md` | no production benchmark |

## Status rules

- **PASS**: the check ran and met its expected result.
- **PARTIAL**: a real subset works and a named part does not (G62, G68, G92).
- **BLOCKED**: cannot be executed here for a stated reason (G40 provider, G56–G59 actual durations, G75 off-host anchor).
- **FAIL**: none.

## Raw artifacts

| File | Contents |
|---|---|
| `artifacts/e66/test_results.json` | pytest suites |
| `artifacts/e66/lab.json` | 100 scenarios |
| `artifacts/e66/invariants.json` | 26 invariants + Z3 |
| `artifacts/e66/benchmark.json` | 240 runs, graph, specialists, local HTTP adapter |
| `artifacts/e66/longrun.json` | actual short run + accelerated 10k |
| `artifacts/e66/capabilities.json` | 75 manifests + adapter probe |
| `artifacts/e66/demo-bundle/` | v3 bundle: graph, workers, grants, verification, ClawX |
| `artifacts/e66/replication.json` | push, clone, bundle evidence |

## Reproduce

```bash
python3 scripts/evolution66/build_evidence.py
python3 -c "import json;print(json.load(open('artifacts/e66/gate_results.json'))['counts'])"
```
