# E61 Limitations and Unverified Claims

Do not claim any of the following:

1. **Real SPIFFE/SPIRE integration** — no `spire-agent`/`spire-server`; the adapter is BLOCKED.
2. **Real external identity provider integration** — no OIDC/OAuth/SCIM endpoint was exercised.
3. **Real cross-company federation** — the two organizations are local simulations.
4. **Global real-time revocation** — only local in-process propagation was measured.
5. **Hardware-attested identity** — no TEE quote was produced or verified.
6. **Universal framework compatibility** — only the custom bundle and local MCP gate were tested.
7. **Production MCPGate enforcement** — the gate exists and is tested, but the production proxy is not wired.
8. **Third-party audit or certification** — none.
9. **Byzantine fault tolerance for external IdPs** — PBFT does not make an external IdP or DNS BFT.
10. **100,000-identity scale** — only 100 / 1,000 / 10,000 were measured.
11. **TLA+ proof** — Z3 models only; TLA+ tools are not installed.
12. **Historical records were identity-verified** — old E60 records are legacy/unbound.

## What is verified

- 35 E61 tests pass.
- 30/30 lab attacks blocked; 0 false denials.
- 15/15 invariants hold; Z3 negations unsat for three relations.
- Offline verifier returns VALID and typed failures.
- E60 tests pass after the additive identity binding.
- Local mTLS handshake and X.509/JWT-SVID validation are real cryptography.

## Evidence class

Implementation and test evidence only. No customer, production deployment, independent party or
certification is involved.
