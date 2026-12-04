# Evolution 68 — ClawX Workforce Evidence API

## What it is

A durable, tenant-scoped read model of workforce evidence behind ClawX. It is a projection: the signed mission
bundle and its offline verifier remain the source of truth. The frontend never becomes the source of truth.

Storage: SQLite index (`index.db`) + content-addressed objects (`objects/<aa>/<sha256>`) + copied bundles
(`bundles/<tenant>/<bundle_id>`). Events are hash-chained per `(tenant, mission)`. Ingestion is idempotent.

Implementation: `cain_workforce/clawx_store.py`; routes in `clawx-site/server.py`; page `clawx-site/workforce.html`.

## Routes

| Method | Path | Auth | Purpose |
|---|---|---|---|
| GET | `/api/workforce/overview` | read token | missions, agents, fields, tasks, decisions, model calls, memory, endurance, bundles |
| GET | `/api/workforce/missions` | read token | mission list |
| GET | `/api/workforce/missions/<id>` | read token | mission detail: agents, tasks, decisions, model calls, bundle |
| GET | `/api/workforce/missions/<id>/events` | read token | chained event page (`limit`, `offset`) |
| GET | `/api/workforce/verify/<id>` | read token | recompute the event chain |
| GET | `/api/workforce/bundles` | read token | bundle index |
| GET | `/api/workforce/health` | read token | store path and row counts |
| POST | `/api/workforce/ingest` | ingest token | ingest `bundle_dir` under the import root, or an endurance record |
| GET | `/api/workforce/public/overview` | none | public demo tenant, only when both flags are on |
| GET | `/api/missions` | read token or fallback | E65 bridge if configured; otherwise workforce missions |

Headers: `X-CAIN-Read-Token`, `X-CAIN-Ingest-Token`, `X-CAIN-Tenant`. Tenant defaults to
`CLAWX_DEFAULT_TENANT` (default `public-demo`).

Ingestion rejects any `bundle_dir` outside `CLAWX_WORKFORCE_IMPORT_ROOT` (path traversal refused).

## Environment (deployment prerequisites — not enabled in production)

```bash
CLAWX_WORKFORCE_STORE=/var/lib/cain/clawx-workforce-store
CLAWX_WORKFORCE_IMPORT_ROOT=/var/lib/cain/evidence
CLAWX_READ_TOKEN=<read token>
CLAWX_INGEST_TOKEN=<ingest token>
CLAWX_DEFAULT_TENANT=<tenant>
# public read-only demo (optional):
CLAWX_PUBLIC_DEMO=1
CLAWX_WORKFORCE_PUBLIC=1
CLAWX_PUBLIC_TENANT=public-demo
```

The production `clawx-site.service` was **not** reconfigured and no deploy was performed. The `/api/missions` 404
was because the E65 bridge requires `CLAWX_READ_TOKEN`; the workforce fallback activates when the token is unset
and the store exists, or when `CLAWX_WORKFORCE_PUBLIC=1`.

## Local verification performed

- public overview → HTTP 200 (`public-demo`, 2 missions, 3,000 verified tasks, 1,500 agents at the time of test)
- authenticated overview without tenant → HTTP 200 (default tenant)
- unauthenticated read → HTTP 401
- ingest unauthorized → HTTP 401
- ingest authorized → HTTP 201 (100-worker bundle)
- `bundle_dir=/etc` → HTTP 400 (outside import root)
- tenant `other` → 0 missions, 0 agents (isolation)
- event chain verify → `{"ok": true, "events": 1, "problems": []}` for an ingested bundle

## Limitations

Local durable storage only; not off-host durability and not an independent trust anchor. No SSE (polling). No
operator mutation controls. Public exposure is flag-gated. The signed bundle remains authoritative if ClawX is
unavailable.
