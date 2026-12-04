# Authorization Model

## Delegation

The mission authority issues child grants. A grant binds mission, child, parent, parent grant id, capabilities,
side-effect classes, op budget, depth and expiry. A child cannot exceed its parent; expiry is clamped.

## Per-operation

`ChildAuthority.authorize` checks mission, revocation, signature, expiry, capability, side effect, op budget and
replay. The operation digest binds operation, capability, resource, parameters, mission, child and side effect.

## Two-sided check

Parent: authorize before sending. Worker: verify grant and re-check capability/side effect/budget/replay. The
worker cannot widen the parent's decision.

## What this does not cover

- Per-task audience (single host).
- Revocation racing a task already accepted (the worker checks at acceptance, not continuously).
- A compromised parent key.
- Native tool authorization (OS/database/cloud permissions must still apply).

## Commit-time

The parent's decision is taken immediately before dispatch; the worker checks on receipt. There is no
transactional commit boundary for remote effects beyond the local artifact write.
