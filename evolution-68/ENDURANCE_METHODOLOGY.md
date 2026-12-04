# Endurance Methodology

Implementation: `cain/aos/endurance.py`. Evidence: `artifacts/e68/endurance.json`.

## Measured

A 1,000-worker fork fleet ran tasks and stayed alive for a fixed wall-clock duration. Recorded:

- actual start/stop timestamps (UTC);
- workers registered; tasks ok/failed;
- startup seconds;
- elapsed seconds;
- aggregate worker-hours = Σ(process alive time) / 3600;
- p50/p95 task latency;
- PSS and RSS at end;
- host identity.

Two runs: 1,000 workers, 35.7–44.0 s elapsed, **5.56–6.76 aggregate worker-hours**, 1,000 tasks, 0 failures, ~5.2 GB PSS.

This is **process-alive worker time**, not model inference and not mission endurance.

## Targets vs achievements

| Target | Status |
|---|---|
| 5.56 measured aggregate worker-hours | measured |
| 10,000 aggregate worker-hours | NOT ACHIEVED (~30 min at 1,000 workers) |
| 100,000 / 1,000,000 | NOT ACHIEVED |
| 1-hour mission | BLOCKED |
| 24 / 72 / 168-hour mission | BLOCKED |

## Why blocked

A dedicated persistent host, an operator on call, durable storage outside `/tmp`, log rotation and provider
credentials are required. This host runs production services; the assignment forbids production changes.

## Rules

- Never add virtual-clock hours to actual worker-hours.
- Never count registered-but-not-started workers.
- Never count task wall time as worker time.
- Report failures and PSS, not only successes.

## Fabric campaign method (2026-11-13)

`scripts/evolution68/endurance_campaign.py` starts N real worker processes, keeps them alive for a requested
wall-clock duration, submits real governed work, and samples state every minute. Each completed run appends one JSON
line to `artifacts/e68/endurance-campaign.jsonl`; a partial sample is written every five samples with
`complete:false`.

`aggregate_worker_hours = sum(process_alive_seconds) / 3600`, where process-alive time starts at plan creation and
ends at the stop timestamp for workers still alive. It therefore includes spawn/enrollment time; it is **available
agent time**, not productive inference time. It is never derived from a virtual clock.

`scripts/evolution68/summarize_endurance.py` sums only `mode: ACTUAL` runs into `artifacts/e68/endurance-total.json`
and reports the 1,000-hour and 10,000-hour milestones separately. A milestone is `true` only when the sum of real
runs reaches it; multiple runs are listed individually, never merged into a single fake run.
