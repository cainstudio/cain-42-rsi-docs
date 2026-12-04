# Long-Duration Testing

Implementation: `cain/aos/longrun.py`, `worker.py`. Evidence: `artifacts/e66/longrun.json`,
`artifacts/e66/benchmark.json`.

## What actually ran

| Test | Mode | Duration | Result |
|---|---|---|---|
| Short real-time mission | ACTUAL | **~6.0 s wall clock** | completed, crash recovered, duplicate suppressed |
| 10,000-hour lifecycle | ACCELERATED | 0.07 s wall, 10,000+ virtual hours | completed, 0 duplicate effects |
| 720 h / 1,000 h lifecycles | ACCELERATED | <0.1 s each | completed |
| Actual 1 h | — | **BLOCKED** | not run |
| Actual 24 h | — | **BLOCKED** | not run |
| Actual 72 h | — | **BLOCKED** | not run |
| Actual 168 h | — | **BLOCKED** | not run |

No accelerated row is described as operating time. Only ~6 seconds genuinely elapsed.

## Real-time runner

`run_long_mission(mode=ACTUAL)` uses `RealClock`; worker leases are short so crash recovery does not sleep for
an hour. It records steps, checkpoints, recovery, duplicate deliveries and journal integrity.

## Accelerated runner

`VirtualClock` advances per step by `hours*3600/steps`. Faults: worker crash + lease reclaim, duplicate
delivery, invalid output + retry, DB close/reopen, clock drift, network loss (re-adopt), authority revocation
(suspend), budget exhaustion (pause).

## Why the long soaks are blocked

This environment is a shared host with production services; uninterrupted 1–168-hour runs would compete for
CPU/disk and require a persistent supervisor, log rotation, provider credentials and an operator on call. The
assignment forbids production deployment and does not authorize that. The runner is deterministic and
configurable; the exact command for an authorized persistent host is in `OPERATOR_GUIDE.md`.

## Honest statement

> CAIN has a durable, resumable architecture tested over accelerated virtual time and a ~6-second real run. It
> has not demonstrated 24/72/168 hours of actual operation.
