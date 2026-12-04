# E61 Workload Identity

## Implemented and tested

`cain/identity_federation/workload.py` implements:

1. **Strict SPIFFE ID parsing** (`SpyffeID`): scheme, trust domain, path segments, no `..`, no query,
   no fragment, no userinfo.
2. **JWT-SVID**: compact JWS with `alg=EdDSA`, `iss/sub/aud/iat/nbf/exp/jti/scope`; signature, issuer,
   audience, subject, expiry, not-before, future-issued and replay (`jti`) checks.
3. **X.509-SVID**: CA→leaf chain verification, validity, BasicConstraints (leaf not CA), clientAuth EKU,
   exactly one SPIFFE URI SAN, trust-domain and expected-subject checks.
4. **Real local mTLS probe** (`mtls_probe`): a TLS 1.3 handshake on 127.0.0.1 where the client verifies
   the server and the server requires and verifies the client certificate, then the SAN is parsed as a
   SPIFFE ID.
5. **Software Ed25519 credential** for local tests, clearly named `SOFTWARE_ED25519`.

## Not implemented / blocked

- **SPIRE agent/server transport**: `SPIREAdapter.available()` is false because `spire-agent` and
  `spire-server` are not installed. `fetch_svid()` raises `BlockedIntegration`; it does not invent a SVID.
  `SoftwareTestDouble` is labelled `SOFTWARE_TEST_DOUBLE_NOT_SPIRE`.
- **Cloud workload identity** (AWS IRSA, GCP workload identity, Azure federated credentials): NOT_IMPLEMENTED.
- **OIDC discovery / JWKS rotation**: the caller pins the issuer key; no JWKS fetch/rotation.
- **SCIM provisioning**: NOT_IMPLEMENTED.
- **Certificate revocation lists / OCSP**: not fetched; E61 uses its own revocation registry.

## Validation rules

A credential is never accepted because its signature is valid. The checks are: issuer, audience,
subject/identity mapping, intended purpose (scope), expiration/not-before, revocation state, trust domain,
and delegation ancestry. Unknown issuer/revocation state fails closed.

## Security notes

Private keys are generated in memory for tests and are never written into prompts, logs, source or agent
memory. The quickstart writes only public anchors/owner keys and the signed bundle; it does not write the
private keys.
