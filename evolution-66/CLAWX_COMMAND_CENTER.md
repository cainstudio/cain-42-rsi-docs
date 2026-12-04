# ClawX Command Center

Implementation: `clawx-site/missions.html|js|css`, `clawx-site/server.py`, `cain/aos/clawx.py`.
Tests: `test_clawx_command_center_*`, E65 HTTP tests.

## Sections

| Section | Data |
|---|---|
| Overview | objective, status, completion %, elapsed, events, checkpoints, recoveries, verifications, cost |
| Live agents | worker id, role, status, granted capabilities |
| Strategy | milestones completed/pending/blocked; plan JSON when a PLAN event exists |
| Governance | authority record, verification results, risk decisions |
| Timeline | chronological, class badges, filters/search/pagination |
| Recovery | receipts and recovery events |
| Deliverables | name + sha256 |
| Demo banner | shown when the server runs with `CLAWX_DEMO=1` |

## Evidence classes

`MODEL_PROPOSAL`, `AGENT_REPORTED`, `CAIN_DECISION`, `OBSERVED`, `VERIFIED` are distinct badges and text.
An agent's "done" is `AGENT_REPORTED`, never `VERIFIED`.

## Access

- `CLAWX_READ_TOKEN`: GET only.
- `CLAWX_ADMIN_TOKEN`: GET and ingest (for operator tooling).
- `CLAWX_INGEST_TOKEN`: POST only.
- If no read token is configured, `/api/missions*` returns 404 (off, not open).
- Tenant is required and validated; files are per-tenant.
- Ingest body ≤ 256 KiB; event type/class/severity validated; duplicate `event_id` suppressed; access logged.

## Live updates

The page polls every 5 s when visible and live-refresh is checked, with exponential backoff on failure.
There is no SSE/WebSocket stream; "live" means polling.

## Status

Local integration, not deployed. Production tokens are unset; the production ClawX site therefore does not
serve mission data. G68 is PARTIAL because reconnect/load behaviour was not stress-tested.
