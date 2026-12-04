# Evolution 62 Roadmap (proposed)

1. **Wire the identity gate into the production MCP proxy** and test alternate clients/direct API bypasses.
2. **Real SPIRE/SPIFFE integration** in a disposable cluster: workload attestation, SVID rotation, bundle
   endpoint, trust-domain federation.
3. **OIDC/OAuth 2.1 + DPoP + token exchange** against a real test IdP; issuer/JWKS rotation.
4. **SCIM lifecycle** for owner/agent provisioning and transfer.
5. **OpenID SSF/CAEP/RISC receiver** for security-event propagation; measure revocation propagation.
6. **Hardware attestation** (TPM/SEV-SNP/Nitro) with a real quote and a labelled simulated fallback.
7. **Framework adapters** with conformance tests: LangGraph, CrewAI, AutoGen, A2A, MCP clients.
8. **Multi-region revocation** with measured detection/enforcement times and partition behaviour.
9. **100k-identity benchmark** on provisioned infrastructure.
10. **TLA+ models** for identity binding, delegation attenuation and revocation.
11. **Independent audit** of the identity layer and the offline verifier.
12. **Public E61 page** only after the above, with the limitations printed.

Do not build a new identity standard. Compose SPIFFE, OAuth, SCIM, OpenID SSF and W3C VC where they fit.
