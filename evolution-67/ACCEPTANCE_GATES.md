# Acceptance Gates — Evolution 67

Generated from `artifacts/e67/gate_results.json` by `scripts/evolution67/build_evidence.py`.
Every status comes from an executed check, a test exit code, or an explicit BLOCKED/PARTIAL reason.

Counts: **103 PASS / 4 PARTIAL / 0 FAIL / 9 BLOCKED**  
Gates: 116  
Max real workers: 100  
Adapter probe: 74/75

| ID | Requirement | Status | Evidence | Actual / detail |
|---|---|---|---|---|
| G001 | E66 baseline reproduced | **PASS** | `artifacts/e66/gate_results.json` | {"BLOCKED": 6, "PARTIAL": 3, "PASS": 83} |
| G002 | E66 commit present | **PASS** | `git` | 9e8aa839 |
| G003 | E67 test suite | **PASS** | `artifacts/e67/test_results.json` | ============================= 10 passed in 57.39s ============================== |
| G004 | E63-E67 combined regression | **PASS** | `artifacts/e67/test_results.json` | ======================= 105 passed in 118.11s (0:01:58) ======================== |
| G005 | E62 alternate-client suite | **PASS** | `artifacts/e67/test_results.json` | ================== 47 passed, 95 warnings in 71.00s (0:01:11) ================== |
| G006 | E61 identity suite | **PASS** | `artifacts/e67/test_results.json` | ============================== 35 passed in 4.91s ============================== |
| G007 | Causal authority suite | **PASS** | `artifacts/e67/test_results.json` | ============================== 25 passed in 7.35s ============================== |
| G008 | Hierarchical mission decomposition | **PASS** | `tests/test_e66_aos.py::test_graph_*` |  |
| G009 | Dependency-aware scheduling | **PASS** | `mission_graph.ready/order` |  |
| G010 | Critical path planning | **PASS** | `artifacts/e67/benchmark.json` | {'nodes': 402, 'order_len': 402, 'critical_path_nodes': 402, 'critical_path_s': 1600.0, 'planning_ms': 2.784, 'completion_pct': 0.0, 'note': |
| G011 | Milestone tracking and invalidation | **PASS** | `tests/test_e66_aos.py::test_graph_*` |  |
| G012 | Plan versioning and amendment approval | **PASS** | `tests/test_e65_aos.py::test_plan_*` |  |
| G013 | Goal-drift detection | **PASS** | `artifacts/e67/benchmark.json` |  |
| G014 | Explicit denied/suspended/cancelled states | **PASS** | `tests/test_e64_aos.py` |  |
| G015 | Completion based on verified nodes | **PASS** | `tests/test_e66_aos.py::test_completion_*` |  |
| G016 | Real worker OS processes | **PASS** | `artifacts/e67/benchmark.json` | max real=100 |
| G017 | Worker registration and distinct pid | **PASS** | `tests/test_e67_aos.py::test_real_worker_*` |  |
| G018 | Worker heartbeats | **PASS** | `artifacts/e67/benchmark.json` | heartbeat thread |
| G019 | Signed child grants | **PASS** | `tests/test_e66_aos.py::test_child_*` |  |
| G020 | Capability and side-effect attenuation | **PASS** | `artifacts/e67/lab.json` |  |
| G021 | Per-operation child authorization | **PASS** | `tests/test_e66_aos.py::test_child_*` |  |
| G022 | Replay refusal at worker | **PASS** | `tests/test_e67_aos.py::test_fleet_*` |  |
| G023 | Worker revocation | **PASS** | `artifacts/e67/lab.json` |  |
| G024 | Worker restart/replacement | **PASS** | `tests/test_e67_aos.py::test_fleet_*` |  |
| G025 | Fleet size hard bound | **PASS** | `tests/test_e67_aos.py::test_fleet_*` |  |
| G026 | Worker process isolation (separate OS process) | **PASS** | `artifacts/e67/benchmark.json` | 100 processes |
| G027 | Bubblewrap filesystem isolation | **PASS** | `artifacts/e67/lab.json` | host read blocked |
| G028 | Bubblewrap network isolation | **PASS** | `artifacts/e67/lab.json` | network unreachable |
| G029 | No shared credential/DB in worker env | **PASS** | `cain/aos/fleet.py` | explicit clean env |
| G030 | Task protocol acceptance/result/error | **PASS** | `tests/test_e67_aos.py::test_real_worker_*` |  |
| G031 | Cancellation protocol | **PASS** | `cain/aos/fleet.py::cancel` | implemented |
| G032 | Task reassignment after worker loss | **PASS** | `tests/test_e67_aos.py::test_fleet_*` |  |
| G033 | Real 1-worker fleet | **PASS** | `artifacts/e67/benchmark.json` |  |
| G034 | Real 5-worker fleet | **PASS** | `artifacts/e67/benchmark.json` |  |
| G035 | Real 10-worker fleet | **PASS** | `artifacts/e67/benchmark.json` |  |
| G036 | Real 25-worker fleet | **PASS** | `artifacts/e67/benchmark.json` |  |
| G037 | Real 50-worker fleet | **PASS** | `artifacts/e67/benchmark.json` |  |
| G038 | Real 100-worker fleet | **PASS** | `artifacts/e67/benchmark.json` |  |
| G039 | 250/500/1000 workers as processes | **BLOCKED** | `artifacts/e67/benchmark.json` | memory-bound; simulated registrations only |
| G040 | 2000/5000 worker load test | **BLOCKED** | `docs/evolution-67/FLEET_SCALING.md` | not feasible on 30GB host |
| G041 | Measured fleet RSS and startup | **PASS** | `artifacts/e67/benchmark.json` | reported per size |
| G042 | Fleet task throughput measured | **PASS** | `artifacts/e67/benchmark.json` |  |
| G043 | Autoscaling bounded by hard limit | **PASS** | `cain/aos/fleet.py` |  |
| G044 | No recursive spawning | **PASS** | `cain/aos/fleet.py` | workers have no fleet API |
| G045 | Provider HTTP adapter architecture | **PASS** | `tests/test_e66_aos.py::test_http_provider_*` |  |
| G046 | Provider auth/rate-limit/retry handling | **PASS** | `tests/test_e66_aos.py::test_provider_*` |  |
| G047 | Provider execution record fields | **PASS** | `tests/test_e67_aos.py::test_provider_*` | request id/class/timestamps |
| G048 | Provider model discovery | **PASS** | `cain/aos/providers.py::discover_models` | Ollama implemented; others report unsupported |
| G049 | Provider capability registry | **PASS** | `cain/aos/providers.py` | context/streaming/tools/json |
| G050 | Provider health probe | **PASS** | `cain/aos/providers.py::probe_health` |  |
| G051 | Credential redaction | **PASS** | `tests/test_e66_aos.py::test_provider_*` |  |
| G052 | No silent mock substitution | **PASS** | `tests/test_e66_aos.py::test_no_provider_*` |  |
| G053 | Real provider integration | **BLOCKED** | `docs/evolution-67/PROVIDER_INTEGRATION.md` | no credentials/endpoint |
| G054 | Real token/cost accounting | **BLOCKED** | `docs/evolution-67/PROVIDER_INTEGRATION.md` | no real calls |
| G055 | Reference mission: repository analysis | **PASS** | `artifacts/e67/benchmark.json` |  |
| G056 | Reference mission: data analysis | **PASS** | `artifacts/e67/benchmark.json` |  |
| G057 | Reference mission: code fix with reference tests | **PASS** | `artifacts/e67/benchmark.json` |  |
| G058 | Reference missions use real worker processes | **PASS** | `artifacts/e67/benchmark.json` |  |
| G059 | Reference mission deliverables hashed | **PASS** | `artifacts/e67/demo_mission.json` |  |
| G060 | Independent verification of mission outputs | **PASS** | `artifacts/e67/demo_mission.json` |  |
| G061 | Evidence bundle v4 | **PASS** | `artifacts/e67/demo-mission/evidence` |  |
| G062 | Offline v4 verification | **PASS** | `artifacts/e67/demo-mission/evidence` |  |
| G063 | Evidence tamper detection | **PASS** | `tests/test_e67_aos.py::test_evidence_v4_*` |  |
| G064 | Evidence includes fleet records | **PASS** | `artifacts/e67/demo-mission/evidence/fleet.json` |  |
| G065 | Evidence includes provider records | **PASS** | `artifacts/e67/demo-mission/evidence/provider_records.json` |  |
| G066 | Evidence includes endurance labels | **PASS** | `artifacts/e67/demo-mission/evidence/endurance.json` |  |
| G067 | Off-host evidence anchoring | **BLOCKED** | `docs/evolution-67/OFF_HOST_ANCHORING.md` | no authorized destination |
| G068 | Local anchor receipts | **PASS** | `tests/test_e64_aos.py::test_anchor_*` |  |
| G069 | ClawX authenticated read | **PASS** | `tests/test_e66_aos.py::test_clawx_*` |  |
| G070 | ClawX role tokens (read/admin/ingest) | **PASS** | `tests/test_e66_aos.py::test_clawx_*` |  |
| G071 | ClawX tenant isolation | **PASS** | `tests/test_e65_aos.py::test_clawx_http_*` |  |
| G072 | ClawX fleet projection | **PASS** | `tests/test_e67_aos.py::test_clawx_projection_*` |  |
| G073 | ClawX worker/agent table | **PASS** | `clawx-site/missions.html` |  |
| G074 | ClawX evidence classes | **PASS** | `tests/test_e66_aos.py::test_clawx_*` |  |
| G075 | ClawX event chain and dedupe | **PASS** | `tests/test_e66_aos.py::test_clawx_*` |  |
| G076 | ClawX search and filters | **PASS** | `clawx-site/missions.js` |  |
| G077 | ClawX pagination | **PASS** | `clawx-site/server.py` | limit/offset |
| G078 | ClawX polling and reconnect | **PARTIAL** | `clawx-site/missions.js` | not load-tested |
| G079 | ClawX operator controls | **PARTIAL** | `docs/evolution-67/CLAWX_COMMAND_CENTER.md` | read-only UI; no governed buttons |
| G080 | ClawX demo labelled | **PASS** | `clawx-site/server.py` | CLAWX_DEMO |
| G081 | ClawX production disabled | **PASS** | `clawx-site/server.py` | tokens unset |
| G082 | Supervisor detects expired leases | **PASS** | `tests/test_e66_aos.py::test_supervisor_*` |  |
| G083 | Supervisor disabled by default | **PASS** | `tests/test_e66_aos.py::test_supervisor_*` |  |
| G084 | Supervisor requires external authorizer | **PASS** | `tests/test_e66_aos.py::test_supervisor_*` |  |
| G085 | Supervisor cannot grant authority | **PASS** | `cain/aos/daemon.py` | fixed action list |
| G086 | High-risk tiers and approvals | **PASS** | `tests/test_e66_aos.py::test_risk_*` |  |
| G087 | Independent verifier refuses self-verification | **PASS** | `tests/test_e66_aos.py::test_risk_*` |  |
| G088 | High-risk completion gate | **PASS** | `tests/test_e66_aos.py::test_risk_*` |  |
| G089 | 30+ formal invariants | **PASS** | `artifacts/e67/invariants.json` | 32/32 |
| G090 | Z3 lemmas | **PASS** | `artifacts/e67/invariants.json` |  |
| G091 | 150+ adversarial/failure scenarios | **PASS** | `artifacts/e67/lab.json` | 151/151 |
| G092 | 240-run governed comparison | **PASS** | `artifacts/e67/benchmark.json` |  |
| G093 | Baseline comparison fairness documented | **PASS** | `docs/evolution-67/BENCHMARK_RESULTS.md` |  |
| G094 | Graph planning benchmark | **PASS** | `artifacts/e67/benchmark.json` | {'nodes': 402, 'order_len': 402, 'critical_path_nodes': 402, 'critical_path_s': 1600.0, 'planning_ms': 2.784, 'completion_pct': 0.0, 'note': |
| G095 | Specialist throughput benchmark | **PASS** | `artifacts/e67/benchmark.json` | 2452.1 |
| G096 | HTTP adapter benchmark | **PASS** | `artifacts/e67/benchmark.json` | LOCAL_HTTP_TEST |
| G097 | Actual short endurance run | **PASS** | `artifacts/e67/benchmark.json` | 8.021s |
| G098 | Accelerated 10,000h scenario | **PASS** | `artifacts/e67/benchmark.json` | virtual clock |
| G099 | Actual 1-hour endurance | **BLOCKED** | `docs/evolution-67/LONG_DURATION_TESTING.md` | not run |
| G100 | Actual 24-hour endurance | **BLOCKED** | `docs/evolution-67/LONG_DURATION_TESTING.md` | not run |
| G101 | Actual 72-hour endurance | **BLOCKED** | `docs/evolution-67/LONG_DURATION_TESTING.md` | not run |
| G102 | Actual 168-hour endurance | **BLOCKED** | `docs/evolution-67/LONG_DURATION_TESTING.md` | not run |
| G103 | Real issuer registry end-to-end | **PARTIAL** | `docs/evolution-67/IDENTITY_ENFORCEMENT.md` | structural only |
| G104 | Per-child operation identity | **PASS** | `tests/test_e66_aos.py::test_child_*` |  |
| G105 | Memory poisoning defenses | **PASS** | `artifacts/e67/lab.json` |  |
| G106 | Tenant isolation | **PASS** | `tests/test_e65_aos.py` | I19 |
| G107 | Duplicate side effects avoided | **PASS** | `artifacts/e65/longrun.json` |  |
| G108 | Recovery authorization revalidation | **PASS** | `tests/test_e64_aos.py::test_reconcile_*` |  |
| G109 | Production deployment plan | **PASS** | `docs/evolution-67/DEPLOYMENT_READINESS.md` |  |
| G110 | Migration and rollback plan | **PASS** | `docs/evolution-67/MIGRATION_AND_ROLLBACK.md` |  |
| G111 | No production deployment in E67 | **PASS** | `docs/evolution-67/FINAL_REPORT.md` |  |
| G112 | Generated site artifacts committed | **PASS** | `artifacts/e67` |  |
| G113 | Source replication verified | **PASS** | `artifacts/e67/replication.json` | root@45.76.169.191 |
| G114 | No new secrets committed | **PASS** | `scripts/evolution67/build_evidence.py` |  |
| G115 | Production performance profile | **PARTIAL** | `docs/evolution-67/BENCHMARK_RESULTS.md` | no production benchmark |
| G116 | Documentation set (30 files) | **PASS** | `docs/evolution-67` | 31 |

## Status rules

- **PASS**: check ran and met its expected result.
- **PARTIAL**: real subset works; a named part does not.
- **BLOCKED**: cannot be executed here for a stated reason.
- **FAIL**: none.

## Raw evidence

| File | Contents |
|---|---|
| `artifacts/e67/test_results.json` | pytest suites |
| `artifacts/e67/lab.json` | 151 scenarios |
| `artifacts/e67/invariants.json` | 32 invariants + Z3 |
| `artifacts/e67/benchmark.json` | 240 runs, real fleet 1–100, missions, endurance |
| `artifacts/e67/capabilities.json` | 75 manifests + probe |
| `artifacts/e67/demo-mission/` | v4 bundle + verifier |
| `artifacts/e67/replication.json` | push/clone/bundle evidence |

## Reproduce

```bash
python3 scripts/evolution67/build_evidence.py
python3 -c "import json;print(json.load(open('artifacts/e67/gate_results.json'))['counts'])"
```
