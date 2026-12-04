# Commit-time authorization

Code: `engine.authorize` issues a commit token; `engine.commit` is the boundary.

Token (Ed25519, domain `cain57.commit-token.v1`): token_id, action node, action digest, delegation, full chain ids, policy digest, approval id, resource, expected resource version, issued_at, expires_at (default 30 s), audience.

`commit` opens a SQLite `BEGIN IMMEDIATE` transaction on its own connection and, inside it:
1. token signature + audience, 2. freshness (not expired), 3. single use (`used_tokens`), 4. action node intact and digest equal; committed value equals the authorized value digest, 5. **full delegation chain re-verified** (identity, signatures, attenuation, revocation, expiry) and identical to the authorized chain, 6. approval still valid (exists, signed by a pinned principal, bound to this action, unexpired, unrevoked), 7. policy digest unchanged, 8. resource version unchanged (compare-and-swap), 9. trajectory + flow re-evaluated against the current task state, 10. budget charged.
Then, in the same transaction: consume the token, write spend, write the resource, write COMMIT and EFFECT nodes and the effects row; `COMMIT`. Any failure → `ROLLBACK`, and a COMMIT_REJECTED decision node with the reason.

Why this closes TOCTOU for the governed store: revocations (`graph.revoke`) also run as `BEGIN IMMEDIATE` transactions on the same database, so a revocation is either ordered before the commit (the commit sees it) or after the durable effect (it governs the next effect).

The test execution boundary is a real transactional store (SQLite), not production. External services without transactions: `external.run_external` — PREPARE (the same full revalidation, consuming the token and writing an idempotent reservation) → freshness re-check → DISPATCH with an idempotency key → OBSERVE (independent GET) → RECONCILE → COMPENSATE if authority was revoked inside the external window. **This is not atomic and is not described as atomic**; the window is narrowed and recorded.
