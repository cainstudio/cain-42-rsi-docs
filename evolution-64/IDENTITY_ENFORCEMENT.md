# Identity Enforcement — E60/E61/E62 at the boundary

## What exists and what E64 did

E62 implements the enforcement boundary: `cain/enforcement_fabric/gate.py` binds a typed decision to a pinned
issuer commit, an identity bundle, an Authority Witness, a caller assertion and server-side state, then issues a
single-use permit that the handler validates with `permit.py`. `cain/mcp_proxy.py` wires the gate behind
`CAIN_MCPGATE_REQUIRE_IDENTITY=1` or `CAIN_MCPGATE_IDENTITY_CONFIG`.

E64 integrates it as an **option** on the AOS decision path:

```python
MissionAuthority(e62_gate=gate)
```

When present, `authorize_operation` calls `gate.pre_authorize(capability, parameters)`. A gate refusal makes the
mission decision non-executable even if mission policy said ALLOW. The AOS layer never widens the gate.

## Status: PARTIAL, stated plainly

The reference missions run **without** the gate. Enabling it requires:

- a pinned issuer commit (`PinnedIssuerCommit`) with issuer keys,
- a populated identity registry and delegation records,
- a populated `BoundaryStore` with revocation state,
- caller assertions signed by the acting agent.

None of that is configured by default, and E64 does not fabricate it. Gate G36 is PARTIAL for this reason.

## What **is** enforced without E62

- The operation must name the contract's `agent_identity`; a foreign agent is refused (`AGENT_NOT_BOUND_TO_MISSION`).
- Capability must be on the contract allowlist.
- Revocation hook (if supplied) returns REVOKED/UNKNOWN → non-executable.
- Decision is bound to the exact operation digest and expires; substitution and replay are refused.
- Completion requires evidence.

These are mission-level checks, not workload-identity verification. Do not describe them as E61 identity
enforcement at the boundary.

## What E64 did not do

- Did not repopulate the E62 identity registry.
- Did not run a new SPIRE/OIDC exercise; E62's labs remain the evidence for those adapters, and E62 reports them
  as local integration labs, not production IdP integration.
- Did not test alternate-client bypass against a live MCPGate deployment; E62's bypass lab is the record.
- Did not change production gateway defaults. `CAIN_MCPGATE_REQUIRE_IDENTITY` remains opt-in, so the production
  MCP path is not identity-gated by default. This is a real gap and is listed in the limitations.

## Correct public sentence

> Mission-level authorization is deterministic and enforced in the AOS runtime. The E62 identity gate can be
> bound into that decision; it is not enabled by default in the reference missions and has not been validated
> end-to-end against production MCP traffic in this evolution.

## Next step (E65)

Make the gate mandatory in a "production" profile: construct the authority only with a gate, a populated
registry and a pinned issuer set; refuse to start otherwise. Then run the E62 bypass lab against that profile.
