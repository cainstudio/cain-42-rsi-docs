# E61 Credential Lifecycle and Revocation

## States

`Credential` has `issued_at`, `expires_at`; lifecycle operations are represented by issuing a new
credential and revoking the old one. The revocation registry supports kinds `agent`, `credential`, `grant`,
`trust_anchor`, `organization`.

## Revocation semantics

`RevocationRegistry.revoke(kind, id, effective_at, reason, actor)` writes a hash-chained entry.
`state(kind, id, now)` returns:

- `REVOKED` if `revoked_at <= now`
- `VALID` if no entry or the revocation is future-dated
- `UNKNOWN_REVOCATION_STATE` only through a `CachedRevocationView` whose source is unavailable

A disconnected enforcement point must return UNKNOWN; the commit gate denies. It must not silently treat an
unreachable registry as VALID.

## Effect on authority

- **Agent session**: the next governed commit resolves the current identity; a non-ACTIVE lifecycle denies.
- **Capability tokens / E60 witness**: the witness is re-evaluated at commit; revocation epoch or binding
  change makes it stale/revoked.
- **Child delegations**: chain verification checks every parent/child actor and grant id.
- **Pending approvals**: E60 re-checks approval at commit.
- **Running/queued workflows**: the next boundary call denies; an already-durable effect is not undone.
- **Federated organizations**: link suspension/termination denies new cross-org decisions.
- **Evidence verification**: old signed evidence remains verifiable; it is not deleted.

## Measured locally

`artifacts/e61/bench.json`: revocation lookup p50 ~0.23–0.26 ms, p99 ~0.35–0.43 ms for 100/1k/10k
identities. Propagation is in-process, immediate for the next decision. **This is not a measurement of
global or multi-host propagation.**

## What is not claimed

No instantaneous global revocation. No CRL/OCSP fetch. No OpenID SSF/CAEP transport. No multi-region
propagation measurement. A disconnected enforcement point's behaviour is governed by its configured
fail-closed policy, which E61 implements as UNKNOWN → DENY.
