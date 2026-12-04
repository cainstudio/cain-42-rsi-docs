# Mission Lifecycle

`CREATED -> UNDERSTANDING -> PLANNING -> PLANNED -> CAPABILITY_SELECTION -> AUTHORIZATION_PENDING -> AUTHORIZED ->
EXECUTING -> OBSERVING -> VERIFYING -> COMPLETED -> ARCHIVED`

Failure and interruption paths: `BLOCKED`, `REPLANNING`, `RECOVERING`, `WAITING`, `IMPROVEMENT_PENDING`, `REJECTED`,
`CANCELLED`, `FAILED`.

## Invariants

- `EXECUTING` requires an `AUTHORIZATION` event with `decision=ALLOW`.
- `AUTHORIZED` requires all required human approvals.
- `COMPLETED` requires at least one passing verification event for every declared criterion and an independent verifier.
- A refused operation never becomes an execution; there is no edge from a refusal to `EXECUTING`.
- Terminal states cannot re-enter an executing state.
- Every transition is appended to a SHA-256 hash-chained journal; a checkpoint is recovery aid, not authority.

## Resume

`MissionLifecycle.resume()` replays the journal, loads the last verified checkpoint and reports whether the mission is
recoverable. The verifier replays every edge independently; an illegal edge fails the bundle.
