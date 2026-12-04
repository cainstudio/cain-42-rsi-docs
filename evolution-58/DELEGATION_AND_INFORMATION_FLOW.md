# Delegation and information flow

The fabric reuses the E57 causal graph unchanged: monotonic attenuation (actions, resources, money, expiry, depth),
2/4/8/16-hop containment and information-flow policy are measured in E57 (`tests/test_evolution57_causal.py`,
`docs/evolution-57/MULTI_HOP_DELEGATION_SPEC.md`). E58-specific: every protected system receives the full chain and
refuses at commit if any chain node is revoked. No new E58 information-flow scenarios.
