# Standards and interoperability

| standard | E58 use | status |
|---|---|---|
| JSON canonical form (RFC 8785-style, E57 `sha`) | request digest, evidence node ids | used |
| Ed25519 | evidence node signatures (E57 graph) | used |
| PostgreSQL triggers / roles | commit enforcement | used (PostgreSQL 16) |
| git push options + pre-receive | push enforcement | used |
| Terraform saved plans + `show -json` | plan digest | used |
| OPA / Cedar / AuthZEN | external policy decision | NOT integrated; the E57 engine decides |
| SPIFFE | adapter/workload identity | NOT integrated |
| Sigstore / in-toto / SLSA | artifact provenance | NOT verified in E58 (digest binding only) |
| OpenTelemetry | tracing | NOT integrated |
| MCP / A2A | transport | E58 governs the effect, not the transport; no new MCP code |
Adopt rather than invent: the obvious next steps are an AuthZEN/OPA decision adapter and cosign/in-toto verification
inside the git adapter.
