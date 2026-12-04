# Proactive Agent Runtime

## What exists

- `cain/aos/invariants.py::i19_proactive_within_lease` — an activity-window predicate: activity is inside
  `[lease_start, lease_end]` or it is not permitted.
- `cain_a75_engines/proactive` (CAIN-A75-0xx) — a review engine for a supplied proactive-agent record.
- Lease fields in the mission contract model: the contract has `time_budget_s` and a `constraints` list where a
  lease is expressed; there is no first-class `lease` dataclass.

## What does not exist

The specification asks for: explicit duration, lease expiration, renewal, wake conditions, event subscriptions,
scheduled checkpoints, work windows, quiet periods, resource limits, cancellation, emergency stop, ownership
handoff, renewal approval.

Only these are implemented: a time budget, cancellation, resource limits, and a lease predicate used by the
invariant checker. There is no scheduler, no event subscription mechanism, no wake-on-change loop, no renewal
protocol and no handoff record.

This document therefore does **not** claim a proactive agent runtime. It claims a lease predicate and a
review engine.

## Recommended shape for Evolution 64

1. A `MissionLease` record with `starts_at`, `ends_at`, `renewals`, `approved_by`, `scope`, `trigger`.
2. A scheduler process that evaluates triggers, checks the lease before each wake, and journals every wake.
3. Renewal as an explicit human decision; an agent cannot renew itself.
4. Emergency stop wired to the kernel's `cancel()` and to the E62 boundary.
5. A test that a wake outside the window performs no engine call and leaves state unchanged.

Until that exists, any public statement about "continuous agents" must say "designed, not implemented".

## Honesty note

The existence of `cain_a75_engines/proactive` is not evidence of a runtime. That engine reviews a record; it
does not wake itself. This distinction is the same one the repository's honesty rules apply elsewhere:
a review engine is not an execution capability.
