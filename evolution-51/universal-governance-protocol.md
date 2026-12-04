# Universal governance protocol (cain.governance.v1)

Schemas: `cain.governance.request.v1`, `cain.governance.decision.v1`,
`cain.governance.result.v1`.

Request fields: identity, action, policy_context, request_id, created_at, expires_at, protocol.
Action fields: tool, operation, resource, parameters, risk, requested_capabilities,
delegation_chain.

Validation is strict. Unknown top-level, identity or action fields are rejected. An identity with
`authenticated=true` and `auth_method=ASSERTED` is rejected.

Error taxonomy: `REQUEST_NOT_AN_OBJECT`, `UNKNOWN_*_FIELDS`, `IDENTITY_FIELD_REQUIRED`,
`ACTION_FIELD_REQUIRED`, `AUTHENTICATED_WITH_ASSERTED_METHOD`,
`ILLEGAL_STATE_TRANSITION`.

Versioning: additive fields require a new schema version; unknown fields are rejected rather than
ignored. Compatibility policy: adapters may support older native shapes, not older protocol schemas.
