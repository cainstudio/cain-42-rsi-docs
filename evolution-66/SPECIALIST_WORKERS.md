# Specialist Workers

Implementation: `cain/aos/childauth.py`, `workers.py`. Tests: `test_child_*`, `test_worker_*`, lab E66-07..22.

## Identities and grants

Every worker has its own `worker_id` and a signed `ChildGrant` issued by the mission authority. A grant binds:

mission, child id, parent id, parent grant id/digest, capability set, side-effect classes, operation budget,
depth, issue/expiry, authority public key and signature.

`ops_used` is excluded from the signature (it is a mutable counter), so authorization can increment it without
invalidating the grant.

## Attenuation

`issue` refuses capability, side-effect, operation-budget and depth expansion. A child expiry is clamped to the
parent's expiry. A child cannot equal its parent.

## Per-operation authorization

Before a handler runs, `ChildAuthority.authorize` checks mission, revocation, signature, expiry, capability,
side-effect, operation budget and replay. The operation digest binds operation name, capability, resource,
parameters, mission, child and side-effect. A repeated identical operation is `REPLAY`.

This is a real per-child gate, not an envelope check at delegation time.

## Pool behaviour

- `max_concurrency` bounds active workers.
- `heartbeat` records liveness.
- `revoke` revokes a worker and its descendants.
- `replace` retires a failed worker and creates a replacement.
- `run_task` refuses untrusted status, records denials, and accepts a result only with evidence.
- `aggregate` returns AGREED, CONFLICT or NO_ACCEPTED_RESULT; a conflict never picks a winner.

## Collusion and conflict

`detect_collusion` reports:

- identical output digests across different workers (`duplicate_outputs`);
- multiple digests for the same task (`conflicting_results`).

This is structural evidence for review. It is **not proof of collusion**, and no statistical similarity claim
is made.

## What is not implemented

- Process-per-worker isolation (workers are objects in one process).
- Per-worker memory/credential stores.
- Model-level identity for workers.
- Reputation or trust scoring (and it would never grant authority).
- Parallel threads (the pool is sequential; concurrency is a bound, not a scheduler).
