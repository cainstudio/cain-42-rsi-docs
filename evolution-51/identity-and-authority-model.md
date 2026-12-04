# Identity and authority

Canonical identity: organization, project, owner, principal, instance, model provider, model id,
framework, framework version, session, execution environment, authenticated, auth method.

`ASSERTED` is not authenticated. A session becomes authenticated only with an HMAC token issued by
the runtime (`SessionAuthenticator`). Every consequential action requires an authenticated identity.

Capabilities bind principal, tool, parameters (request digest), policy version `e51-p1`,
governance epoch `e51-g1`, expiry and a single-use nonce. Delegation is allowed up to depth 3;
the chain root must be the policy principal; the executing principal may not appear in the chain;
requested capabilities must be a subset of the policy's allowed tools.

Identity rotation/revocation: `revoke_authority` advances a monotonic epoch; tokens issued before
it are refused. Session token expiry is checked on every call.
