# Acceptance Gates — Evolution 68

Generated from `artifacts/e68/gate_results.json` by `scripts/evolution68/build_evidence.py`.

**40 PASS / 4 PARTIAL / 0 FAIL / 6 BLOCKED** · 50 gates

| ID | Requirement | Status | Implementation | Test | Evidence | Notes |
|---|---|---|---|---|---|---|
| G001 | Distributed worker architecture | **PASS** | `cain/aos/fleet.py; worker_daemon.py` | `tests/test_e68_aos.py::test_fork_fleet_*` | `artifacts/e68/scale.json` | pre-fork OS processes, grants, heartbeats |
| G002 | 100 real worker regression | **PASS** | `fleet.spawn_batch` | `tests/test_e67_aos.py` | `artifacts/e67/benchmark.json` | 100 real workers in E67 |
| G003 | 250 real workers | **PASS** | `fleet.spawn_batch` | `scripts/evolution68/build_evidence.py::scale` | `artifacts/e68/scale.json` |  |
| G004 | 500 real workers | **PASS** | `fleet.spawn_batch` | `scripts/evolution68/build_evidence.py::scale` | `artifacts/e68/scale.json` |  |
| G005 | 1,000 real workers | **PASS** | `fleet.spawn_batch` | `scripts/evolution68/build_evidence.py::scale` | `artifacts/e68/scale.json` |  |
| G006 | Multi-host scheduling | **PASS** | `fleet.spawn_remote; scheduler.py` | `tests/test_e68_aos.py::test_remote_worker_*` | `artifacts/e68/multihost.json` | one remote process; same administrative domain |
| G007 | Durable mission recovery | **PASS** | `worker.py; intent.py; kernel.py` | `tests/test_e64_aos.py; test_e65_aos.py` | `artifacts/e64; e65` | restart/reconcile tested |
| G008 | Real model-provider integration | **BLOCKED** | `providers.py adapters` | `tests/test_e66_aos.py::test_http_provider_*` | `docs/evolution-68/LIMITATIONS_AND_UNVERIFIED_CLAIMS.md` | no credentials/endpoint; 0 real calls |
| G009 | Model cost accounting | **BLOCKED** | `providers.py` | `none` | `docs/evolution-68/LIMITATIONS_AND_UNVERIFIED_CLAIMS.md` | no real spend |
| G010 | Continuous authorization | **PASS** | `childauth.py; governance.py` | `tests/test_e66; test_e67` | `artifacts/e66/lab.json` |  |
| G011 | Real endurance measurement | **PARTIAL** | `endurance.py` | `tests/test_e68_aos.py::test_endurance_*` | `artifacts/e68/endurance.json` | 6.7581 worker-hours; no 1h+ mission |
| G012 | Worker identity and issuer registry | **PARTIAL** | `childauth.py; E62 gate` | `tests/test_e65; test_e66` | `docs/evolution-68/SECURITY_THREAT_MODEL.md` | structural gate; no real issuer |
| G013 | Compromised-worker isolation | **PASS** | `fleet bwrap; grants; lab` | `tests/test_e68_aos.py` | `artifacts/e68/lab.json` | bwrap blocks host read/network; grants bound |
| G014 | Independent mission verification | **PASS** | `reference_missions67; highrisk.py` | `tests/test_e67_aos.py` | `artifacts/e67/demo-mission/evidence` |  |
| G015 | Durable ClawX evidence storage | **PASS** | `evidence_store.py` | `tests/test_e68_aos.py::test_evidence_store_*` | `artifacts/e68/evidence_store.json` | SQLite + content-addressed objects |
| G016 | Public ClawX mission API | **PARTIAL** | `clawx-site/server.py /api/public` | `tests/test_e68_aos.py::test_public_clawx_*` | `artifacts/e68/test_results.json` | implemented behind CLAWX_PUBLIC_DEMO; production not enabled |
| G017 | Off-host evidence anchoring | **PARTIAL** | `ssh_anchor.py` | `tests/test_e68_aos.py::test_ssh_anchor_*` | `artifacts/e68/multihost.json` | different host, same administrative domain |
| G018 | Offline evidence verification | **PASS** | `scripts/evolution67/verify_e67_offline.py` | `tests/test_e67_aos.py::test_evidence_v4_*` | `artifacts/e67/demo-mission/evidence` |  |
| G019 | Host reboot recovery | **BLOCKED** | `none` | `none` | `docs/evolution-68/LIMITATIONS_AND_UNVERIFIED_CLAIMS.md` | no reboot orchestration implemented |
| G020 | Adversarial distributed-fleet testing | **PASS** | `lab68.py` | `tests/test_e68_aos.py` | `artifacts/e68/lab.json` | 171/171 |
| G021 | Pre-fork COW worker memory measurement | **PASS** | `fleet.stats pss` | `artifacts/e68/scale.json` | `artifacts/e68/scale.json` | PSS reported, not only RSS |
| G022 | Scheduler placement | **PASS** | `scheduler.FleetScheduler` | `tests/test_e68_aos.py::test_scheduler_*` | `artifacts/e68/test_results.json` |  |
| G023 | Backpressure | **PASS** | `scheduler.BackpressureController` | `tests/test_e68_aos.py::test_scheduler_*` | `artifacts/e68/test_results.json` |  |
| G024 | Hard fleet bound | **PASS** | `fleet.spawn` | `artifacts/e68/lab.json` | `E68-02` |  |
| G025 | Worker grant attenuation | **PASS** | `childauth.py` | `artifacts/e68/lab.json` | `` |  |
| G026 | Per-operation authorization | **PASS** | `childauth.py; worker_daemon.py` | `artifacts/e68/lab.json` | `` |  |
| G027 | Replay protection | **PASS** | `worker_daemon; childauth` | `artifacts/e68/lab.json` | `` |  |
| G028 | Bubblewrap host/network isolation | **PASS** | `fleet bwrap` | `artifacts/e67/lab.json` | `` |  |
| G029 | Remote worker over SSH | **PASS** | `fleet.spawn_remote` | `tests/test_e68_aos.py::test_remote_worker_*` | `artifacts/e68/multihost.json` |  |
| G030 | Evidence store tenant isolation | **PASS** | `evidence_store.py` | `tests/test_e68_aos.py::test_evidence_store_*` | `artifacts/e68/evidence_store.json` |  |
| G031 | Evidence store chain tamper detection | **PASS** | `evidence_store.verify_chain` | `tests/test_e68_aos.py::test_evidence_store_*` | `artifacts/e68/evidence_store.json` |  |
| G032 | Content-addressed artifacts | **PASS** | `evidence_store.put_artifact` | `tests/test_e68_aos.py::test_evidence_store_*` | `artifacts/e68/evidence_store.json` |  |
| G033 | Retention policy recorded | **PASS** | `evidence_store.set_retention` | `tests/test_e68_aos.py::test_evidence_store_*` | `artifacts/e68/evidence_store.json` |  |
| G034 | Public demo labelled | **PASS** | `clawx /api/public` | `tests/test_e68_aos.py::test_public_clawx_*` | `artifacts/e68/test_results.json` |  |
| G035 | Provider execution records | **PASS** | `providers.py` | `tests/test_e67_aos.py::test_provider_*` | `artifacts/e67/benchmark.json` |  |
| G036 | Credential redaction | **PASS** | `providers.py; verifiers` | `tests/test_e66_aos.py::test_provider_*` | `artifacts/e66/lab.json` |  |
| G037 | No silent mock substitution | **PASS** | `providers.ProviderRouter` | `tests/test_e66_aos.py::test_no_provider_*` | `artifacts/e66/test_results.json` |  |
| G038 | 36 formal invariants | **PASS** | `check68.py` | `tests/test_e68_aos.py::test_e68_invariants_hold` | `artifacts/e68/invariants.json` |  |
| G039 | Z3 lemmas | **PASS** | `check66/67` | `artifacts/e68/invariants.json` | `` |  |
| G040 | Endurance aggregate worker-hours | **PASS** | `endurance.py` | `tests/test_e68_aos.py::test_endurance_*` | `artifacts/e68/endurance.json` | 6.7581 h |
| G041 | 10,000 aggregate worker-hours | **BLOCKED** | `endurance.py` | `none` | `artifacts/e68/endurance.json` | target, not achieved |
| G042 | 1/24/72/168h actual mission | **BLOCKED** | `longrun.py` | `none` | `docs/evolution-68/ENDURANCE_METHODOLOGY.md` | no dedicated host |
| G043 | 5,000 real workers | **BLOCKED** | `fleet` | `none` | `artifacts/e68/scale.json` | PSS ~5.1GB at 1000; 5000 ~25GB > host |
| G044 | Existing E61-E67 regression | **PASS** | `tests` | `artifacts/e68/test_results.json` | `` |  |
| G045 | Agentic 75 inventory preserved | **PASS** | `artifacts/e67/capabilities.json` | `E67` | `artifacts/e68/test_results.json` |  |
| G046 | No production deployment in E68 | **PASS** | `none` | `docs/evolution-68/FINAL_REPORT.md` | `docs` |  |
| G047 | Source replication verified | **PASS** | `replicate` | `scripts/evolution68/replicate.py` | `artifacts/e68/replication.json` |  |
| G048 | No new secrets | **PASS** | `scripts/evolution68/build_evidence.py` | `artifacts/e68/test_results.json` | `` |  |
| G049 | Deployment plan and approvals | **PASS** | `docs/evolution-68/FINAL_REPORT.md` | `docs` | `docs/evolution-68` |  |
| G050 | Documentation set | **PASS** | `docs/evolution-68` | `docs` | `docs/evolution-68` | 11 |

## Rules

- **PASS**: executed evidence exists.
- **PARTIAL**: subset works; limitation named.
- **BLOCKED**: prerequisite missing (provider credentials, dedicated host, memory, reboot orchestration).
- **FAIL**: none.

## Reproduce

```bash
python3 -m pytest tests/test_e68_aos.py -q
python3 scripts/evolution68/build_evidence.py
python3 -c "import json;print(json.load(open('artifacts/e68/gate_results.json'))['counts'])"
```
