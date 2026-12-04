# Proactive Runtime

Implementation: `cain/aos/proactive.py`. Tests: `test_proactive_*`.

## What exists

A `MissionLease` requires:

- lease id, owner, objective;
- explicit scope list;
- `starts_at` / `ends_at`;
- a trigger (`interval` with `period_s`, `event` with an event id, or `condition`);
- a budget map;
- a **named human approver** (empty/`agent`/`self`/`system` refused);
- a max fire count.

`ProactiveScheduler` is **disabled by default**. `register` refuses when disabled, so an accidental import cannot
start background work. When enabled:

- `tick(now, event_id)` returns due leases;
- an occurrence key dedupes: interval uses `(lease, bucket)`, event uses `(lease, event_id)`, condition uses a
  minute bucket;
- `fires` is capped by `max_fires`;
- expired, cancelled or exhausted leases do not fire;
- `snapshot()`/`restore()` preserve the fired set, so a restart does not duplicate an occurrence;
- `cancel` requires a named actor.

## What does not exist

- No process or thread that calls `tick` on a schedule.
- No event bus, subscription registry or wake mechanism.
- No automatic mission creation: a fire returns a lease record; a supervisor must create the mission through the
  kernel and authority.
- No renewal protocol. A lease cannot be extended; a new lease is a new approval.
- No quiet hours, work-window policy or handoff record.
- No production activation. The scheduler is off; nothing in the deployment starts it.

## Safe operational statement

> CAIN AOS has a lease model and a disabled-by-default scheduler that will not fire twice for the same
> occurrence. It does not run background agents by itself. Continuous operation requires an operator-run
> scheduler, and each fired mission still goes through the mission kernel and authority.

## Recommended E65

1. A supervisor daemon with an explicit `--enable-proactive` flag, a single-writer lock, and journaled wakes.
2. Lease renewal as a human action with a new expiry.
3. Event subscriptions with an authenticated producer.
4. A kill switch that cancels all leases and suspends their missions.
5. A test that a fired mission is denied when its lease expired between the tick and the authority call.
