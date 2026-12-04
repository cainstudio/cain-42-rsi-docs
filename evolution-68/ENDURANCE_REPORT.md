# Evolution 68 — Endurance Report

## Method

`scripts/evolution68/endurance_campaign.py` starts N real worker processes, keeps them alive for a requested
wall-clock duration, submits real governed work, samples PSS/worker/task/decision state every minute, and records
actual start/stop timestamps, host identity and process-alive seconds.

`aggregate_worker_hours = sum(process_alive_seconds) / 3600`. This is available agent time, **not** model inference.
No virtual clock is used. A partial sample is labelled `complete:false`.

## Latest record

See `artifacts/e68/endurance-campaign-latest.json` and the append-only
`artifacts/e68/endurance-campaign.jsonl`.

## Targets

| Target | Status |
|---|---|
| 1,000 aggregate worker-hours | target; only claimed if the record's `aggregate_worker_hours` reaches it |
| 10,000 aggregate worker-hours | target, NOT achieved |
| 1 / 24 / 72 / 168-hour continuous mission | BLOCKED (shared host, no dedicated capacity) |

## Honesty rules

- Never convert virtual hours into elapsed hours.
- Never count a registered identity as an alive process.
- Never count idle capacity as inference time.
- The E65/E67 accelerated 10,000-hour scenarios remain ACCELERATED virtual clocks and are not operation.


## Measured 2026-11-13 (fabric campaign)

| Run | Workers | Elapsed | Real worker-hours | Mode |
|---|---|---|---|---|
| `run-…-1000` | 1,000 | 3,601.6 s | 995.31 | ACTUAL |
| `run-…-500` | 500 | 120.6 s | 16.23 | ACTUAL |
| E67-fleet record | 1,000 | 44.0 s | 6.76 | ACTUAL (separate path) |
| **Total** | | | **1,018.29** | real runs, no virtual clock |

The **1,000 aggregate worker-hour milestone is reached** by real process-alive runs. The 10,000-hour target is not.
Records: `artifacts/e68/endurance-campaign.jsonl`, `endurance-campaign-latest.json`,
`endurance-campaign-2-latest.json`, `endurance-total.json`.
