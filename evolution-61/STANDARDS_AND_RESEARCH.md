# E61 Standards and Research Review

Status checked against official sources where possible on 2026-11-13. Where a revision or date was not
re-fetched in this environment, it is marked **NOT_REVERIFIED**; do not quote it as a current revision.
Internet-Drafts are explicitly **not** called final standards.

| Document | Status | Source | Solves | Does not solve | CAIN decision |
|---|---|---|---|---|---|
| NIST AI Agent Standards Initiative / NCCoE agent identity work | Program / drafts; no final agent-identity standard identified | nist.gov | Coordinates agent identity/authorization research | No interoperable profile CAIN can implement today | MONITOR |
| IETF WIMSE architecture and workload identity drafts | Internet-Drafts (WIMSE WG); NOT_REVERIFIED revision | datatracker.ietf.org/wg/wimse | Workload identity, proof tokens, cross-domain patterns | Not final; no single deployment profile | MONITOR / align schemas |
| SPIFFE ID / SVID / Workload API / federation | CNCF specifications, widely implemented | spiffe.io | Stable workload identity and trust-domain federation | Does not define business ownership or authorization | INTEGRATE (validation implemented; SPIRE transport BLOCKED) |
| OAuth 2.0 / 2.1 | OAuth 2.0 RFC 6749 (2012); OAuth 2.1 is an Internet-Draft | datatracker.ietf.org | Delegated access, scopes, audiences | 2.1 not final; bearer tokens need proof-of-possession | INTEGRATE concepts; do not call 2.1 final |
| RFC 8693 Token Exchange | Standards Track (2020) | rfc-editor.org/rfc/rfc8693 | Actor chains, scoped exchange | Does not enforce attenuation by itself | IMPLEMENT (software credential exchange patterns) |
| RFC 8707 Resource Indicators | Standards Track (2020) | rfc-editor.org/rfc/rfc8707 | Audience-bound tokens | No revocation semantics | IMPLEMENT (audience checks) |
| RFC 8705 mTLS | Standards Track (2020) | rfc-editor.org/rfc/rfc8705 | Certificate-bound tokens | Certificate issuance/rotation is out of scope | IMPLEMENT (X.509/mTLS validation) |
| RFC 9449 DPoP | Standards Track (2023) | rfc-editor.org/rfc/rfc9449 | Proof-of-possession for tokens | Not a workload identity by itself | MONITOR |
| RFC 7662 / 7009 | Standards Track (2015/2013) | rfc-editor.org | Introspection and revocation | No federation semantics | ALIGN revocation API vocabulary |
| OpenID Connect Core | Final specification (OpenID Foundation) | openid.net | Human/org authentication | Not an agent workload identity | INTEGRATE later |
| OpenID Shared Signals / CAEP / RISC | OpenID specifications; status varies by document | openid.net | Continuous security-event propagation | Transport and trust establishment are non-trivial | MONITOR; E61 uses a local revocation registry |
| AuthZEN Authorization API | OpenID Foundation specification; NOT_REVERIFIED status | openid.net | Standard authorization query/decision API | Does not define identity ownership | MONITOR |
| A2A Agent Cards / security | A2A specification (Linux Foundation); version NOT_REVERIFIED | a2a-protocol.org | Agent discovery and task exchange | Agent Card is not proof of ownership | MONITOR; no A2A integration claimed |
| MCP authorization | MCP specification, evolving; NOT_REVERIFIED revision | modelcontextprotocol.io | Tool/resource authorization for MCP | Not an identity federation | INTEGRATE at boundary (local gate only) |
| SCIM 2.0 (RFC 7643/7644) | Standards Track (2015) | rfc-editor.org | User/group lifecycle provisioning | Not an agent identity lifecycle | ROADMAP |
| W3C Verifiable Credentials 2.0 | W3C Recommendation (2025); NOT_REVERIFIED date | w3.org | Portable signed claims | Does not define agent ownership or authority | MONITOR |
| Sigstore / in-toto / SLSA | OpenSSF/CNCF specs; SLSA 1.0 (2023) | slsa.dev, sigstore.dev | Artifact provenance and supply-chain integrity | Not runtime identity or delegation | INTEGRATE later |
| SPIFFE federation | SPIFFE spec, CNCF | spiffe.io | Trust-domain bundle exchange | Does not make every agent trusted | IMPLEMENT local equivalent; real SPIFFE bundle exchange BLOCKED |

## Conclusion

The defensible design is composition, not a new identity standard: SPIFFE-shaped workload identity,
OAuth-style audience/scope attenuation, SCIM-shaped lifecycle, OpenID-style continuous signals, all bound
to CAIN's E60 witness and execution boundary. E61 implements the local, testable core and leaves real
external transports explicitly blocked.
