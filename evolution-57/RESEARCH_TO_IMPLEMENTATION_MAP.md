# Research → implementation map

| Idea (source) | E57 implementation | Test |
|---|---|---|
| Commit-time authorization for the exact effect (2607.10487, 2609.37475) | `engine.commit`: token bound to action digest, chain, policy digest, approval, resource version; revalidated in one transaction | `test_commit_time_rejections[*]` |
| Reject-and-rerun, idempotent reservation (2609.31490) | rejected commits write a COMMIT_REJECTED decision; `external.run_external` reserves with an idempotency key | `test_external_non_transactional_protocol` |
| Session-bound attenuating delegation (AgentCap 2611.00729, HDP 2604.04522) | `graph.delegate` + `effective_authority` (signed per hop, task/session/audience binding) | `test_depth_containment[2,4,8,16]` |
| Untrusted-model threat model, 4 adversaries (2609.00267) | lab scenarios: confused deputy, replay/stolen delegation, injection on high-risk, compromised sub-agent | `bench.scenarios` |
| Confidentiality labels, deterministic IFC (FIDES 2505.23643) | `policy.Lattice`, `FlowPolicy`, aggregation rules | `test_trajectory_and_flow_controls` |
| Data cannot steer control (CaMeL 2503.18813) | partial: provenance tag `untrusted_args` forces approval on high-risk actions; authority only from DELEGATION nodes | scenario `prompt_injection_high_risk_without_approval` |
| TOCTOU in agents (2508.17155) | store-level ordering of revoke vs commit; thread races | `implementation_checks` races |
| AgentDojo (2406.13352) | no-LLM compromised-agent replay with unchanged scoring | `scripts/evolution57/agentdojo_replay.py` |
| AuthZEN, Cedar, OPA, Biscuit, SPIFFE | not integrated in E57 (roadmap) | — |
| ZK verifiable authorization (2607.21325), CAGE (2607.29190), SPIDES | not implemented | — |
