# ClawX Evidence Architecture

Implementation: `cain/aos/evidence_store.py`, `clawx-site/server.py`, `cain/aos/clawx.py`.

## Durable backend

`EvidenceStore` (SQLite + object files):

| Table/dir | Contents |
|---|---|
| `artifacts` | sha256, tenant, bytes, media type, relative path |
| `objects/<aa>/<sha>` | content-addressed artifact bytes (0444, write-once convention) |
| `events` | tenant, mission, chained event payload (prev/digest), unique event id |
| `bundles` | bundle id, schema, manifest digest, verifier exit/output, path |
| `retention` | per-tenant retention days |

Tenant isolation is enforced on every query. Bundle directories are copied into `bundles/<id>`.

## HTTP surfaces

- Authenticated `/api/missions*`: read token (admin also), tenant header/query, ingestion token, filters,
  pagination, redaction, access log.
- **Public demo** `/api/public/missions*`: only when `CLAWX_PUBLIC_DEMO=1`; tenant fixed by
  `CLAWX_PUBLIC_TENANT` (default `public-demo`); read-only; every response marked `demo: true`.
- Production unset → authenticated API 404 and public demo 404.

## What ClawX is not

- It is not the source of truth; bundles and object hashes are.
- It does not authorize execution; it displays and ingests evidence.
- It does not have operator controls in E68 (read-only UI).
- It is not deployed with tokens in production.

## Not implemented

- Object storage (S3) backend: local filesystem objects only.
- WORM/retention enforcement (policy stored, no purge/immutable lock).
- Per-user accounts; shared tokens.
- SSE/WebSocket.
