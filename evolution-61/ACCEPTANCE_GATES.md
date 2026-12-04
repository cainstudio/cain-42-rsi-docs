# E61 Acceptance Gates

Evidence was produced on 2026-11-13 on the build host. A gate is PASS only where code and a reproducible
test/output exist. PARTIAL means part of the gate is real and part is blocked. No gate is marked PASS on
documentation alone.

| Gate | Status | Evidence | Command / path | Limitation |
|---|---|---|---|---|
| G01 forensic baseline | **PASS** | starting commit, component table, test baseline | `docs/evolution-61/FORENSIC_BASELINE.md` | none |
| G02 standards research | **PARTIAL** | 18 standards/drafts table | `STANDARDS_AND_RESEARCH.md` | some revisions not re-fetched; marked NOT_REVERIFIED |
| G03 stable identity schema | **PASS** | `AgentIdentity`, schemas | `cain/identity_federation/model.py`, `schemas/agent-identity.schema.json` | none |
| G04 accountable ownership | **PASS** | owner attestation; self-assert refusal | `registry.py`, `test_e61_identity_model.py` | local registry is the root |
| G05 identity-to-deployment binding | **PASS** | deployment/runtime fields; version replacement test | `test_e61_lab_verifier.py`, `lab.py` | no hardware measurement |
| G06 real workload identity integration | **PASS (local)** | JWT-SVID, X.509-SVID, real mTLS handshake | `workload.py`, `test_e61_workload.py` | SPIRE transport BLOCKED |
| G07 issuer + audience checks | **PASS** | JWT/X509/software checks | `workload.py`, `test_e61_workload.py` | no JWKS rotation |
| G08 credential lifecycle | **PASS** | issue/expire/revoke; lifecycle states | `revocation.py`, `registry.py` | no SCIM |
| G09 rotation tested | **PASS** | stale version after key rotation denied | `lab.py` "key rotation race" | no live key service |
| G10 revocation tested | **PASS** | revoked credential/agent denied, no effect | `test_e61_commit_binding.py`, `lab.py` | local propagation only |
| G11 two isolated trust domains | **PASS** | separate anchors/keys/registries | `scenario.py`, `test_e61_federation_delegation.py` | local simulation |
| G12 cross-org federation handshake | **PASS (local)** | both-signed link; no link/termination denies | `federation.py`, `test_e61_federation_delegation.py` | no network protocol |
| G13 delegation ancestry | **PASS** | chain/parent/leaf checks | `delegation.py` | none |
| G14 attenuation | **PASS** | scope/resource/audience/expiry subset | `test_e61_federation_delegation.py` | none |
| G15 revoked parent blocks child | **PASS** | parent revocation test | `test_e61_federation_delegation.py` | none |
| G16 identity bound to E60 witness | **PASS** | `identity_binding` in signed witness | `witness.py`, `commit_binding.py` | additive field |
| G17 revalidated at commit | **PASS** | E60 refuses missing/mismatched binding | `test_e61_commit_binding.py` | none |
| G18 MCPGate independent enforcement | **PARTIAL** | gate verifies and executes only on ALLOW | `commit_binding.py`, `test_e61_commit_binding.py` | production proxy not wired |
| G19 agent-framework adapter | **PARTIAL** | custom bundle + MCP gate tested | `FRAMEWORK_INTEROPERABILITY.md` | no LangGraph/CrewAI/AutoGen/A2A adapter |
| G20 offline verifier | **PASS** | standalone script, typed statuses | `verifier.py`, `test_e61_lab_verifier.py` | pinned keys required |
| G21 30 adversarial scenarios | **PASS** | 30/30 blocked, 0 false denials | `artifacts/e61/lab.json` | code-level, not infrastructure |
| G22 formal invariants | **PASS (Z3)** | 15/15; three Z3 negations unsat | `artifacts/e61/invariants.json` | TLA+ not run |
| G23 distributed failure tests | **PARTIAL** | 13 deterministic scenarios | `artifacts/e61/failure_matrix.json` | no real partition/IdP outage |
| G24 performance measurements | **PASS** | 100/1k/10k local | `artifacts/e61/bench.json` | not production; 100k not run |
| G25 open-source package | **PASS** | package, schemas, quickstart | `OPEN_SOURCE_INTEROPERABILITY.md` | license review by owner |
| G26 developer quickstart reproduced | **PASS** | 8-step flow; subprocess verifier | `test_e61_lab_verifier.py` | local generated keys |
| G27 HF simulation accurately labelled | **PASS** | static transcript labelled SIMULATED | `integrations/huggingface-space/static/e61.html` | transcript, not live engine |
| G28 public sites checked | **PARTIAL** | E61 claims not advertised; E61 page audit | `PUBLIC_TRUTH_AUDIT.md` | legacy CAIN-45 text not fixed |
| G29 migration and rollback | **PASS** | schema versions, legacy rules | `MIGRATION_AND_RELEASE.md` | no production migration run |
| G30 no critical secrets | **PASS** | no private keys/tokens in E61 files | secret grep in release notes | generated test keys are in-memory |
| G31 existing tests pass | **PARTIAL** | E61 35 + E60 11 + causal 12 + identity 40 | see FINAL_REPORT.md | full repository suite not run |
| G32 release evidence verifiable | **PASS** | offline verifier + artifacts | `artifacts/e61/`, `verify_identity.py` | no third-party audit |

## Counts

- PASS: 26
- PARTIAL: 6 (G02, G18, G19, G23, G28, G31)
- FAIL/BLOCKED: 0
- Not applicable: 0

A PARTIAL is not a completion claim. The open parts are listed in `LIMITATIONS_AND_UNVERIFIED_CLAIMS.md`
and `EVOLUTION_62_ROADMAP.md`.
