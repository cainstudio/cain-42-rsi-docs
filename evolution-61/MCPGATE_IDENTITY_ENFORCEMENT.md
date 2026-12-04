# E61 MCPGate Identity Enforcement

## Boundary sequence

`MCPIdentityGate.evaluate_tool_call` implements:

1. receive the proposed tool call (operation, resource, parameters)
2. identify the acting agent (`acting_agent`; root identity if no delegation)
3. validate the credential (signature, issuer, audience, subject, expiry)
4. resolve the accountable owner (signed attestation; no self-assertion)
5. validate the trust domain / federation link
6. verify the delegation chain (ancestry, attenuation, revocation, expiry)
7. resolve the E60 Authority Witness
8. check current revocation state (unknown → deny)
9. verify the exact operation/resource/parameters and audience
10. invoke the E60 decision
11. require `ALLOW_COMMIT` and a matching identity binding
12. execute exactly once; record an identity decision receipt

The `execute` callback is only called after step 11. Tests assert the counter stays 0 on every denied
path (`tests/test_e61_commit_binding.py`).

## What is not wired

The production `cain/mcp_proxy.py` route is not modified by E61. The gate is a real, tested component that
a deployment can call; it is **not** claimed to be enforced on every production MCP call. No alternate MCP
client bypass analysis was performed against the live proxy.

## Evidence

`cain61.mcp.identity.decision.v1` records the tool-call digest, decision, executed flag, identity status
and reasons. The offline bundle is `run.json`/`bundle.json` style; the standalone verifier is
`verify_identity.py`.
