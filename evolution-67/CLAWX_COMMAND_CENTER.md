# ClawX Command Center

Implementation: `clawx-site/missions.html|js|css`, `server.py`, `cain/aos/clawx.py`.
Tests: `test_clawx_*`.

## Views

- **Fleet**: registered/alive/idle/failed/completed cards, provider records.
- **Mission**: objective, status, completion %, elapsed, checkpoints, recoveries, cost.
- **Agents**: worker id, role, status, granted capabilities.
- **Strategy**: milestones, plan JSON (nodes/critical path), dependency display.
- **Governance**: authority, verification results, risk records.
- **Timeline**: class badge (MODEL_PROPOSAL / AGENT_REPORTED / CAIN_DECISION / OBSERVED / VERIFIED),
  search, type/severity/agent/capability/verification filters, pagination.
- **Recovery / Deliverables**: receipts, deliverable sha256.
- **Demo banner** when `CLAWX_DEMO=1`.

## Access

Read token, admin token, ingest token; tenant header/query; per-tenant files; access log; duplicate event ids;
redaction. API 404 when no read token is configured.

## Operator controls

Not implemented. The UI is read-only; there are no buttons that pretend to act. Governed suspend/cancel/revoke
actions remain an E68 item. G079 PARTIAL.

## Live updates

5 s polling with backoff and visibility check. No SSE/WebSocket. G078 PARTIAL because reconnection was not
load-tested.

## Production

Not deployed; tokens unset; `/api/missions` returns 404 on the public site.
