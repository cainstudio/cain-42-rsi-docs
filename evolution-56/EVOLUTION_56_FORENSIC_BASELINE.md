# Evolution 56 — forensic baseline (Phase A)

Date: 2026-11-12. Branch `evolution-47-48-49`. Baseline taken before any E56 code ran.
Every number below was measured in this session; nothing is carried over from an earlier report without re-running it.

## 1. What Evolutions 48–55 actually left in the repository

| Evolution | Commit | Code that exists | Tests re-run here |
|---|---|---|---|
| 47/48/49 | `4f9cba5b7`, `498ea40b2` | `cain/continuum/hosted_capability.py` (single-use Ed25519 capability, revocation epoch, nonce store), TPM verifier, consequence lab, open core 0.1.0 | evidence file `artifacts/evolution-47-49/test-results.txt` (58 tests); not re-run in E56 |
| 50 | `874b26fed` | `cain/assurance/e50/` broker, synthetic world + oracle, 10 attack strategies, mutation testing of `hosted_capability.py` | 8/8 pass |
| 51 | `cd1819f2a` | `cain/governance/` strict protocol, runtime, 6 adapters (OpenClaw, LangGraph, CrewAI, AutoGen, OpenAI, Anthropic call shapes), conformance | 6/6 pass |
| 52 | `22239ebdb` | `cain/evidence/` RFC 6962 Merkle log, signed tree heads, witnesses, disputes; `auditor-kit/cain_evidence_verify.py` (no CAIN imports) | 6/6 pass |
| 53 | `8a4a32e40` | `cain/controlplane/store.py` tenants, fleets, delegation attenuation, approvals, revocation | 9/9 pass |
| 54 | `8a4a32e40` | `cain/ecosystem/catalog.py`, open-core manifest, release registry | 7/7 pass |
| 55 | `0dcbecb78`, `a20fc191a` | `cain/federation/core.py` two-node federation, durable nonces, signed registry, portable evidence; Node.js verifier | 11 + 2 + 3 pass |

**Baseline: 52/52 tests pass in 35.8 s** (`tests/test_evolution50_*` … `tests/test_evolution55_*`, run with `python3 -m pytest -q`).

## 2. Testing, verification, policy, deployment, rollback and evidence systems already present

- **CI** (`.github/workflows/`): `ci.yml` has jobs `clawx-security-gate`, `authorization-regression-gate` (runs `scripts/ci/run_authorization_suite.py`), `contradicted-claims-gate`, `test`, `lint`, `docker-build`, `tla-verification`, `halloween-2026-beta-gate`; plus `keystone-loop.yml`, `publish-pypi.yml` (never published), `sovereign_evolution_06.yml`. **None of the E50–E55 suites run in CI.** The authorization suite does not include them.
- **Formal**: 10 TLA+ specs under `docs/formal-verification/` and `docs/formal/` (8 with `.cfg`); `tla2tools.jar` is at `/root/tla2tools.jar`. `cain/cain_z3_verifygate.py` exists. `platform-gateway/cain_trust_kernel.py` has `FormalTrustKernelInvariantChecker`.
- **Evolution governance already in the tree**: `cain/governed_evolution/lifecycle.py` composes `cain45/l5/adaptive_governance.EvolutionGate` (signed proposals, protected components, canary, signed rollback) for *learned skill artifacts*. `cain/argus/evolution.py` (EvolutionAssuranceGovernor). `cain/cain_digital_twin.py`, `cain/cain_policy_compiler.py`, `cain/cain_proof_carrying_code.py`.
- **Deployment**: the gateway runs blue (8088) and green (8098) behind Traefik; `scripts/ops/rolling_deploy.py`, `deploy_snapshot.py`, `deploy_availability_test.py`.
- **Evidence**: E52 transparency log + witness receipts; E50/E47-49 signed bundles with standalone verifiers.

## 3. Duplicate or overlapping mechanisms

| Area | Existing | E56 decision |
|---|---|---|
| Self-evolution gate | `governed_evolution` + `EvolutionGate` (skills) | E56 governs **repository code changes and releases**; it does not replace the skill gate. Two approval models now exist; merging them is listed in the roadmap. |
| Digital twin | `cain/cain_digital_twin.py` | E56's twin runs the real E51–E55 modules; the older module was not reused because it does not call them. |
| Policy | `cain_policy_compiler.py`, `controlplane.effective_policy`, `e50.Policy` | E56 adds analysis over a neutral rule format with converters from the two policies the E5x code uses. |
| Formal | TLA+ specs, Z3 verifygate | E56 **runs the existing TLA+ specs with TLC** and adds Z3 models only for invariants they do not cover. |
| Proof-carrying code | `cain_proof_carrying_code.py` (actions) | E56 manifests are for software changes, not actions. |

## 4. Components that must never be modified automatically

Pinned in `cain/assurance/e56/KERNEL_PINS.json` (11 files): `cain/governance/protocol.py`, `cain/governance/runtime.py`, `cain/continuum/hosted_capability.py`, `cain/evidence/{merkle,log,witness}.py`, `cain/federation/core.py`, `cain/controlplane/store.py`, `cain/assurance/e56/{kernel,authority}.py`, `scripts/evolution56/verify_change_manifest.py`.

## 5. Weaknesses and technical debt found during the baseline

Found by reading code, then confirmed by the E56 probes (see `ADVERSARIAL_TEST_REPORT.md`):

1. `ControlPlane.check_delegation` does not consult agent revocation or the parent chain: a revoked agent's delegation still checks OK. **HIGH, reproduced.**
2. `parse_request` accepts any `schema` / `protocol` string and parses it as v1. **MEDIUM, reproduced.**
3. Verifiers (`verify_checkpoint`, `verify_receipt`, `verify_evidence_envelope`) raise `AttributeError` on non-object input instead of a typed refusal. Fails closed, but untyped. **LOW.**
4. `scripts/ci/requirements-authorization.txt` pins packages with published advisories (cryptography 46.0.5, starlette 0.48.0, certifi, pytest, requests). **MEDIUM.**
5. `authorize_cross_org` raises when its durable store is closed (no ALLOW, but the caller must catch).
6. No line-coverage tool installed (`coverage` missing).
7. LangGraph, CrewAI, AutoGen, OpenAI Agents SDK are **not installed** on this host; E55's LangGraph end-to-end result cannot be re-run here.
8. E50–E55 suites are not in CI (above).
