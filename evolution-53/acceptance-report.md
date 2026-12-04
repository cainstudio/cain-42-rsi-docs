# E53 acceptance gates

| Gate | Status | Evidence |
|---|---|---|
| G1 baseline | PASS | `baseline-audit.md` |
| G2 global identity | PASS (local) | store.py, tests |
| G3 tenant isolation | PASS | scoped queries |
| G4 cross-tenant tests | PASS | 2 adversarial tests |
| G5 registry | PASS | 10k inventory measured |
| G6 fleet management | PASS | fleet + bulk tests |
| G7 policy hierarchy | PASS | stricter-wins test |
| G8 delegation attenuation | PASS | escalation tests |
| G9 lifecycle | PASS | transition test |
| G10 approval | PASS | separation-of-duties test |
| G11 revocation at boundary | PASS | capability refused, file unchanged |
| G12 propagation measured | PASS (local) | 567 ms / 10k rows |
| G13 offline agent behaviour | PARTIAL | documented TTL bound; no offline test |
| G14 distributed consistency | PARTIAL | single-writer model documented |
| G15 regional failure/recovery | BLOCKED | no multi-region control plane |
| G16 cross-organization | **NOT IMPLEMENTED** | `cross-organization-governance.md` |
| G17 APIs/SDK | PARTIAL | Python library; no HTTP router |
| G18 independent evidence | PARTIAL | E52 exists; control-plane events not yet committed to the log |
| G19 1,000 inventory | PASS | 0.009 s |
| G20 5,000 inventory | PASS | 0.060 s |
| G21 10,000 inventory | PASS | 0.123 s |
| G22 concurrent authorization | PARTIAL | 230.6/s sequential in-process |
| G23 bulk revocation/policy | PASS | bulk suspend 120.8 ms |
| G24 Hugging Face | PARTIAL | control-plane page uploaded |
| G25 three websites | PARTIAL | cainstudio/mcpgate; clawx redirect |
| G26 no critical bypass | PASS in tested scope | cross-tenant + revocation tests |
| G27 open-source local install | PASS | 0.1.4 archive |
| G28 recovery procedures | PARTIAL | runbook documented, not drilled |

Grades: architecture B, identity B, tenant isolation A−, fleets B+, policy B, delegation B,
lifecycle B, approval B, revocation B+, distributed resilience D, scalability B−, cross-org D,
security B, developer experience B−, production readiness C. Overall **C+**.
