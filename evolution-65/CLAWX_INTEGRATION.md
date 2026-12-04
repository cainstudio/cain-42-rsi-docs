# ClawX Integration

Implementation: `cain/aos/clawx.py`, `clawx-site/server.py` routes, `clawx-site/missions.html|js|css`.
Tests: `test_clawx_*`, `test_clawx_http_*`.

## What it is

ClawX becomes the read-only mission and evidence interface. It does not decide, authorize or mutate a mission.
A displayed event never grants authority.

## Event model

Each event has: `event_id`, `mission_id`, `tenant`, `type`, `cls`, `severity`, `actor`, `subject`, `data`, `at`,
`seq`, `prev`, `digest`.

`cls` is mandatory:

| Class | Meaning |
|---|---|
| MODEL_PROPOSAL | a model suggested something; never authoritative |
| AGENT_REPORTED | an agent claimed progress; not verified |
| CAIN_DECISION | a deterministic decision with a decision id |
| OBSERVED | the runtime observed an effect or state |
| VERIFIED | a deterministic verifier checked a criterion/bundle |

Types: mission created/state, authority, milestone, agent delegated, capability used, memory event, checkpoint,
recovery, model usage, resource, cost, security, approval request, verification, evidence receipt, deliverable.

## Storage and integrity

One JSONL file per tenant+mission under `CLAWX_MISSION_STORE` (outside the web root). Append-only, SHA-256
chained, deduplicated by `event_id`, fsynced. `verify()` detects edits, reordering, truncation (with a pinned
head) and invalid classes. `projection()` derives status, milestones, agents, capabilities, resources, costs and
counts without trusting an agent's summary.

## HTTP surface (default off)

| Method | Path | Requires |
|---|---|---|
| GET | `/api/missions` | `X-CAIN-Read-Token` + tenant |
| GET | `/api/missions/<id>` | same |
| GET | `/api/missions/<id>/events?...` | same; filters type/class/severity/agent/capability/verification, limit/offset |
| POST | `/api/missions/events` | `X-CAIN-Ingest-Token` + tenant, body ≤ 256 KiB |
| GET | `/missions` | static page (data requires a token) |

If `CLAWX_READ_TOKEN` is unset, the API returns 404: the bridge is absent, not open. Ingestion additionally
requires `CLAWX_INGEST_TOKEN`. Tenant comes from a header or query and is validated (no `/`, `\`, `..`).
Access attempts are logged (tenant, mission, path, code, client) without secrets.

## Redaction

Keys matching `secret|token|password|private_key|authorization|api_key|cookie` are replaced with `[REDACTED]`
recursively. Values are not guessed; long strings are truncated.

## UI

`/missions`: token+tenant form (sessionStorage, not a cookie), mission cards, status/authority/chain panel,
milestone columns, filterable timeline with class badges. Evidence cells link to a bundle only when the event
carries an `/evidence/` path; otherwise they show the digest. The page is strict-CSP-safe (external CSS/JS, no
inline handlers).

## What is not done

- No live production deployment of the bridge (tokens not set on the public site).
- No pagination beyond limit/offset; no server-sent events/reconnection.
- No per-user accounts; a shared read token per deployment.
- No signature verification in the UI; it displays digests and links, and the offline verifier is authoritative.
- No write/acknowledge actions (by design).

## Local demonstration

`python3 -m pytest tests/test_e65_aos.py -k clawx_http` starts the real site server on a free port with tokens
and exercises auth, ingest, duplicate suppression, filters, tenant isolation and the page. This is a local
integration, labelled as such.
