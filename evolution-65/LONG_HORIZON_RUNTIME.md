# Long-Horizon Runtime

Implementation: `cain/aos/worker.py`, `cain/aos/longrun.py`. Tests: `tests/test_e65_aos.py`.

## Four execution modes, never conflated

| Mode | Meaning | Measured in E65 |
|---|---|---|
| `ACTUAL` | wall-clock time genuinely elapsed (`time.monotonic`) | a ~6.6 s short run with a worker crash |
| `ACCELERATED` | a virtual clock advanced by the harness; no waiting | 720 h, 1,000 h, 10,000 h lifecycles |
| `SIMULATED` | synthetic work and injected faults | the long-run harness itself |
| `REPLAY` | re-execution from a recorded store | supported by intents/reconciliation, not benchmarked |

The duration matrix labels `actual_1h`, `actual_24h`, `actual_72h`, `actual_168h` as **BLOCKED** because they
were not run for that elapsed duration. The accelerated rows report `virtual_hours`, not hours of operation.

## Durable queue

`MissionQueue` (SQLite, WAL, `BEGIN IMMEDIATE`) holds:

```
task_id, mission_id, step_id, dedupe_key UNIQUE, payload, state,
attempts, max_attempts, lease_owner, lease_until, last_heartbeat, result, error
```

- `enqueue` deduplicates by `dedupe_key`.
- `claim` leases a `PENDING` task, or a `LEASED` task whose lease expired (worker crash).
- `heartbeat` extends a lease only for the owning worker.
- `complete` succeeds only for the owning worker; a foreign worker gets `False`.
- `fail` increments attempts; at `max_attempts` the task becomes `DEAD` (dead-letter), not lost.
- `adopt` re-leases an orphan after a database restart.
- `cancel_mission` cancels pending/leased tasks.
- `reclaim_expired` returns orphaned leases to `PENDING`.

This is at-least-once delivery with a dedupe key, not exactly-once.

## Long-run behaviour

`run_long_mission(hours, steps, mode, faults)`:

1. Creates a mission, advances it to RUNNING, and a mission lease covering the run.
2. Enqueues one task per step with a stable dedupe key and claims it with a worker lease.
3. Appends `EXECUTED` with the step id, completes the task, checkpoints at ~10% intervals.
4. Advances the clock per step (real sleep only in ACTUAL mode).
5. Injects faults at declared indices.
6. At the end, verifies two criteria (all steps durable, journal chain intact) and completes only if both hold.

Measured on the 40-step accelerated run with crash/duplicate/invalid-output/db-restart/network faults:

| Metric | Value |
|---|---|
| Virtual hours | ~10,001 |
| Wall time | < 0.1 s |
| Steps completed | 40/40 |
| Recovered after crash | yes |
| Duplicate deliveries suppressed | 1 |
| Duplicate effects | **0** |
| Dead letters | 0 |
| Completed | yes |

## Fault injection

Implemented: worker crash + lease reclaim, duplicate delivery, invalid output + retry, database close/reopen,
clock drift, network loss (adopt and continue), authority revocation (suspend), budget exhaustion (pause).

Not implemented: real process kill, host reboot, actual network partition, real model outage, disk full.
Those are modelled as an interruption and are labelled as such.

## Heartbeats and duplicate workers

`MissionQueue.claim` is atomic, so two workers cannot hold the same live lease. A crashed worker's lease is
reclaimed after expiry. `duplicate_worker_detected` lists live lease owners; it is informational, not a fence.

## Mission lease enforcement

The long-run runner checks `lease.active(clock.now())` before each step. An expired lease suspends the mission;
no further step executes, and completion is impossible. A test covers a deliberately short lease.

## What "thousands of hours" means here

The **design** is durable and resumable over long periods. The **measurement** is accelerated: a virtual clock
advanced through 10,000 hours in under a second. There is no evidence of 10,000 hours of real operation, and
none is claimed.
