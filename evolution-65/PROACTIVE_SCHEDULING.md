# Proactive Scheduling

Implementation: `cain/aos/proactive.py` (E64). Tests: `test_proactive_*`.

## Safe default

`ProactiveScheduler()` is disabled. `register()` raises `LeaseError` while disabled. An operator must pass
`enabled=True` explicitly. Nothing in the E65 runtime or deployment starts the scheduler.

## Lease requirements

A `MissionLease` requires: id, owner, objective, explicit scope, start/end, a trigger (`interval`, `event`,
`condition`), budget, max fires and a **named human approver**. Empty/`agent`/`self`/`system` approvers are
refused. `cancel` requires a named actor.

## Deduplication

`occurrence_key`:

- interval → `(lease, bucket)` where bucket = `(now - starts_at) // period_s`
- event → `(lease, event_id)`
- condition → `(lease, condition, minute bucket)`

`tick` records fired keys; a repeated tick for the same occurrence returns nothing. `snapshot()/restore()`
preserve the fired set across a restart.

## What this is not

- No daemon, no cron, no event bus.
- No automatic mission creation: a fire returns a lease record; an operator/supervisor must start the mission.
- No renewal protocol; a new lease is a new approval.
- No quiet hours, work windows or handoff.
- No production activation.

## Correct claim

> CAIN has a lease model and a disabled-by-default scheduler that suppresses duplicate occurrences and expires
> leases. It does not run background agents on its own.
