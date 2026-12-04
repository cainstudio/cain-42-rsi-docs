# E61 Cross-Organization Trust Federation

## Model

A federation link is **directional**: the resource organization (`from_org`) accepts credentials issued
under the credential organization's trust domain (`to_org`). Establishing a link requires signatures from
**both** organizations' anchors. The link body binds `from_org, to_org, from_domain, to_domain, scopes,
approved_by, approved_at, expires_at`.

A trusted organization does **not** automatically make every agent in it trusted. The agent still needs a
registered identity, an owner attestation, a valid credential, a valid delegation chain and a passing E60
policy decision. A valid certificate does not authorize a tool call.

## Demonstrated locally

`cain/identity_federation/scenario.py` builds two independent organizations:

- `org:acme` — resource owner, anchor `acme.example`, separate Ed25519 key
- `org:partner` — credential issuer, anchor `partner.example`, separate Ed25519 key
- signed link `org:acme → org:partner`, scopes `mcp:read`, `mcp:write`
- partner agent `cain:agent:partner-researcher` with credential and child `cain:agent:partner-sub`
- a cross-organization MCP read that commits only when the link, credential, delegation and E60 witness
  all pass

## Operations

`Federation.register_org`, `establish_link`, `link_valid`, `suspend_link`, `terminate_link`, `audit`,
`verify_audit`. Suspension/termination takes effect immediately for new decisions; historical evidence is
retained. Anchor substitution breaks the link signature. Link expiry and scope are enforced.

## Limits

This is a **local two-organization simulation**, not a real cross-company federation. There is no network
protocol, no SPIFFE bundle endpoint, no DNS discovery, no trust-anchor distribution service and no real
organization's keys. The signatures and checks are real; the organizations are simulated.
