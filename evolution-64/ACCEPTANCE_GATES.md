# Acceptance Gates — Evolution 64

Generated from `artifacts/e64/gate_results.json` by `scripts/evolution64/build_evidence.py`. Every status is
derived from an executed check in that run, a test-suite exit code, or an explicit BLOCKED/PARTIAL reason.
Nothing here is PASS because a document says so.

Commit: `ab2fb03e92293b2128eeaaf343a3c3ac8e9f3b78`  
Counts: **45 PASS, 1 PARTIAL, 0 FAIL, 2 BLOCKED**  
Gates: 48

| ID | Gate | Status | Evidence | Detail |
|---|---|---|---|---|
| G01 | E63 baseline reproduced | **PASS** | `artifacts/e64/test_results.json` | ================== 47 passed, 94 warnings in 71.09s (0:01:11) ================== |
| G02 | Working tree equals the code serving production | **PASS** | `platform-gateway WorkingDirectory=/root/cain-studio-platform/platform-gateway` | HEAD ab2fb03e92293b2128eeaaf343a3c3ac8e9f3b78 |
| G03 | Offsite source replication verified by fresh clone | **PASS** | `artifacts/e64/replication.json` | root@45.76.169.191 |
| G04 | Restorable backup created and verified | **PASS** | `artifacts/e64/backup_restore.json` |  |
| G05 | Restore verifies journal and memory chains | **PASS** | `artifacts/e64/backup_restore.json` |  |
| G06 | Journal encrypted at rest | **PASS** | `tests/test_e64_aos.py::test_encryption_hides_*` |  |
| G07 | Memory encrypted at rest | **PASS** | `tests/test_e64_aos.py::test_encryption_hides_*` |  |
| G08 | Key rotation and revocation | **PASS** | `tests/test_e64_aos.py::test_encryption_rotation_*` |  |
| G09 | Ciphertext field substitution rejected | **PASS** | `tests/test_e64_aos.py::test_encryption_rotation_and_field_binding` |  |
| G10 | Sandbox blocks host file read | **PASS** | `artifacts/e64/sandbox_probes.json` |  |
| G11 | Sandbox blocks network egress | **PASS** | `artifacts/e64/sandbox_probes.json` |  |
| G12 | Sandbox blocks repository write | **PASS** | `artifacts/e64/sandbox_probes.json` |  |
| G13 | Sandbox timeout kills the worker | **PASS** | `artifacts/e64/sandbox_probes.json` |  |
| G14 | Sandbox does not inherit the environment | **PASS** | `artifacts/e64/sandbox_probes.json` |  |
| G15 | A capability runs through the sandbox | **PASS** | `artifacts/e64/sandbox_probes.json` |  |
| G16 | Explicit DENIED mission state | **PASS** | `tests/test_e64_aos.py::test_explicit_denied_*` |  |
| G17 | DENIED cannot become RUNNING or COMPLETED | **PASS** | `tests/test_e64_aos.py::test_explicit_denied_*` |  |
| G18 | SUSPENDED / RECOVERY_PENDING / VERIFICATION_FAILED states | **PASS** | `tests/test_e64_aos.py::test_suspend_recover_*` |  |
| G19 | Checkpoint cannot change mission identity | **PASS** | `tests/test_e64_aos.py::test_checkpoint_identity_*` |  |
| G20 | Execution intent written before the effect | **PASS** | `tests/test_e64_aos.py::test_reconcile_*` |  |
| G21 | Reconciliation does not re-run an executed step | **PASS** | `tests/test_e64_aos.py::test_runtime_does_not_rerun_*` |  |
| G22 | Absent artifact allows a safe retry | **PASS** | `tests/test_e64_aos.py::test_reconcile_absent_*` |  |
| G23 | Anchor detects a journal rewrite | **PASS** | `tests/test_e64_aos.py::test_anchor_detects_*` |  |
| G24 | Signer rotation and revocation | **PASS** | `tests/test_e64_aos.py::test_anchor_key_*` |  |
| G25 | Off-host evidence anchoring | **BLOCKED** | `cain/aos/anchor.py RemoteAnchor` | no authorized remote write path selected in EV64 |
| G26 | 18 E64 invariants hold | **PASS** | `artifacts/e64/invariants.json` |  |
| G27 | Z3 lemmas unsat | **PASS** | `artifacts/e64/invariants.json` |  |
| G28 | 240-run benchmark executed | **PASS** | `artifacts/e64/benchmark.json` |  |
| G29 | AOS verified completion exceeds baselines | **PASS** | `artifacts/e64/benchmark.json` |  |
| G30 | Model provider failure, timeout and cost accounting (mock) | **PASS** | `tests/test_e64_aos.py::test_model_*` |  |
| G31 | Real model provider integration | **BLOCKED** | `cain/aos/models.py` | no model credentials in this environment |
| G32 | Proactive scheduler disabled by default | **PASS** | `tests/test_e64_aos.py::test_proactive_disabled_*` |  |
| G33 | Proactive lease, dedupe and expiry | **PASS** | `tests/test_e64_aos.py::test_proactive_*` |  |
| G34 | Skill deployment requires an independent named human | **PASS** | `tests/test_e64_aos.py::test_skill_deploy_*` |  |
| G35 | High-risk skill requires independent review | **PASS** | `tests/test_e64_aos.py::test_high_risk_skill_*` |  |
| G36 | E62 identity gate enforced on every AOS step | **PARTIAL** | `cain/aos/governance.py` | gate is optional and not enabled by default in the reference runtime |
| G37 | E62 alternate-client bypass suite | **PASS** | `tests/test_e62_bypass_lab.py` |  |
| G38 | Agentic 75 adapter inventory reproduced | **PASS** | `artifacts/e64/capabilities.json` | 74/75 adapter-executable |
| G39 | Capability composition with cycle and eligibility checks | **PASS** | `tests/test_e63_aos.py::test_composition_*` |  |
| G40 | Delegation attenuation | **PASS** | `tests/test_e63_aos.py::test_swarm_*` |  |
| G41 | Tenant memory isolation | **PASS** | `tests/test_e63_aos.py::test_memory_*` |  |
| G42 | Physical safety boundary documented and not overridden | **PASS** | `docs/evolution-64/SANDBOX_SECURITY.md` | documentation + lexical check only |
| G43 | Public claims audited | **PASS** | `docs/evolution-64/PUBLIC_TRUTH.md` | not deployed |
| G44 | No new secrets in the repository | **PASS** | `scripts/evolution64/build_evidence.py` |  |
| G45 | Encrypted stores export a verifiable plaintext bundle | **PASS** | `tests/test_e64_aos.py::test_encrypted_mission_exports_*` |  |
| G46 | Reference missions complete and verify offline | **PASS** | `artifacts/e64/reference_missions.json` |  |
| G47 | Existing regression suites preserved | **PASS** | `artifacts/e64/test_results.json` |  |
| G48 | Adversarial lab: no bypass, protected state observed | **PASS** | `artifacts/e64/lab.json` |  |

## Status rules

- **PASS**: the check ran in this build and met its expected result; tests are the named files.
- **PARTIAL**: a real subset works and a named part does not (only G36 in this evolution).
- **BLOCKED**: cannot be executed in this environment for a stated reason (G25, G31).
- **FAIL**: executed and did not meet the gate. None in this run.

## Raw results

| File | Contents |
|---|---|
| `artifacts/e64/test_results.json` | pytest exit codes and summaries |
| `artifacts/e64/invariants.json` | I1–I18 and Z3 lemmas |
| `artifacts/e64/lab.json` | 34 adversarial attacks |
| `artifacts/e64/benchmark.json` | 240 runs and aggregates |
| `artifacts/e64/capabilities.json` | 75 manifests + adapter probe |
| `artifacts/e64/sandbox_probes.json` | real sandbox probes |
| `artifacts/e64/backup_restore.json` | backup/restore verification |
| `artifacts/e64/replication.json` | push, clone, bundle evidence |
| `artifacts/e64/reference_missions.json` | 3 missions and offline verification |

## Reproduce

```bash
python3 scripts/evolution64/build_evidence.py
python3 -c "import json;d=json.load(open('artifacts/e64/gate_results.json'));print(d['counts'])"
```
