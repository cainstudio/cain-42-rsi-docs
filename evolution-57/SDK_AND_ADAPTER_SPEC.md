# SDK and adapters

Python SDK = `cain/causal_authority/` (stdlib + `cryptography`; `formal.py` also needs `z3-solver`). Standalone export: `python3 scripts/evolution57/build_sdk.py OUT` writes `OUT/cain_causal/` (with `cain/authority/budget.py` vendored as `_vendor_budget.py`, digest in MANIFEST.json), the demo, both verifiers and `requirements.txt` (`cryptography`).

| Operation | API |
|---|---|
| authority context | `CausalGraph(path)`, `register_principal` |
| register agent | `register_agent(agent_id, pub, principal=, principal_key=, org=)` |
| task-scoped capability | `create_task`, `grant(...)` |
| delegate / attenuate | `delegate(parent_delegation=, delegator_key=, child_agent=, budget=, expires_at=)` |
| record + evaluate action | `CausalEngine.propose`, `authorize` (trajectory + flow) |
| information provenance | action `reads`, `sink`, `provenance` |
| commit revalidation | `CausalEngine.commit(token, new_value=)`; external: `external.run_external` |
| revoke | `CausalGraph.revoke`, `CausalEngine.revoke_approval` |
| effects + evidence | `evidence.observe`, `evidence.export_bundle` |
| verify | `verify_causal_bundle.py`, `causal_verify.mjs` |

Reference integration: the AgentDojo harness wraps every AgentDojo tool call with propose/authorize/commit. The SDK does not replace MCPGate: in a deployment the boundary (`commit`) must sit where the effect happens; an agent that can reach the resource directly bypasses it (see SECURITY_THREAT_MODEL.md). TypeScript: verifier only; no TypeScript engine.
