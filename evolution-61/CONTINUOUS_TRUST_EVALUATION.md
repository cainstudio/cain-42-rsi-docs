# E61 Continuous Identity and Trust Evaluation

## Six separate questions

E61 keeps these distinct; they are never collapsed into one opaque score:

| Question | E61 surface | Failure |
|---|---|---|
| IDENTITY AUTHENTICITY | credential signature/issuer/audience/subject | INVALID / UNKNOWN_ISSUER |
| IDENTITY OWNERSHIP | owner attestation signed by a registered human/org | INVALID |
| WORKLOAD INTEGRITY | SPIFFE ID, X.509/JWT-SVID, deployment/runtime fields | INVALID |
| DELEGATION VALIDITY | chain, attenuation, ancestry, expiry | INVALID_DELEGATION |
| AUTHORIZATION | E60 Authority Witness five properties | DENY/REAUTHORIZE/… |
| COMMIT ELIGIBILITY | revocation state, policy epoch, resource version, nonce | REVOKED/CONFLICT/… |

## Signals consumed

Credential expiry, revocation, identity version changes (rotation/redeployment), organization suspension,
trust-domain change, delegation revocation, policy epoch change, resource version change, nonce replay,
workload measurement change (recorded as a new identity version), and runtime mismatch.

## No opaque trust score

There is no numeric "agent trust score" used as authorization. If a future score is added it must document
inputs, calibration, limitations and must not replace the deterministic E60 decision. The current code has
no such score.

## Continuous re-evaluation

Identity is re-checked:
- when a witness is issued (`issue_bound_witness`)
- at the execution boundary (`MCPIdentityGate.evaluate_tool_call`)
- in the offline verifier

A change to the registry head, credential digest, delegation chain, trust link or revocation state makes
the binding stale. The E60 witness carries `identity_binding`; E60 refuses a witness whose binding does not
equal the state supplied at commit time.
