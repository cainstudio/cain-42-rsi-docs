# Architecture — E65

E65 extends the E64 runtime with durable long-horizon orchestration, mission intelligence, planning/versioning,
ClawX evidence streaming and a v2 evidence bundle. No new moat, no new service tier.

## Module map (new in E65)

| Module | Role |
|---|---|
| `cain/aos/worker.py` | SQLite durable queue: tasks, dedupe keys, worker leases, heartbeats, retries, dead letters |
| `cain/aos/longrun.py` | clock abstraction (ACTUAL/ACCELERATED/SIMULATED), long-run runner, fault injection, duration matrix |
| `cain/aos/intelligence.py` | deterministic mission snapshot: observed / hypothesis / verified, confidence, risks |
| `cain/aos/planning.py` | plan versions, contract amendments, goal-drift detection |
| `cain/aos/clawx.py` | classified mission event stream, hash chain, redaction, projection |
| `cain/aos/evidence65.py` | bundle v2 with plans, decisions, checkpoints, memory, resources, ClawX |
| `cain/aos/invariants65.py`, `check65.py` | I1–I20 with Z3 lemmas |
| `cain/aos/lab65.py` | 68 adversarial/failure scenarios (E63's 34 + 34 new) |
| `cain/aos/benchmark65.py` | 240-run comparison + accelerated duration + drift benchmark |
| `scripts/evolution65/verify_e65_offline.py` | import-free bundle verifier |
| `clawx-site/missions.html`, `missions.js`, `missions.css` | operational mission UI |
| `clawx-site/server.py` | authenticated `/api/missions*` bridge, default off |

## Changed modules

- `memory.py`: three new classes (STRATEGIC, DELEGATION, VERIFIED_SKILL), `search_scored` with explanations,
  consolidation evidence references.
- `governance.py`: `require_identity`, `production()` profile, `production_ready`.
- `runtime.py`: refuses a production-profile mission without an E62-backed authority.

## Execution topology

```
ClawX UI ──read(token)──▶ clawx-site /api/missions ──▶ MissionEventStream (tenant-scoped JSONL, chained)
                                   ▲
                           ClawXBridge (classified events)
                                   ▲
mission contract ─▶ kernel ─▶ authority ─▶ runtime ─▶ durable queue ─▶ worker ─▶ engine
                       │           │             │
                  journal      decision      checkpoint ─▶ Ed25519 receipt ─▶ anchor
                       │
                  plan versions / amendments / drift
                       │
                  intelligence snapshot
                       │
                  evidence bundle v2 ─▶ offline verifier
```

## What is durable

- journal (SQLite + hash chain + optional encryption)
- queue (SQLite: task, state, attempts, lease, dedupe key)
- checkpoints (digest-bound)
- memory (SQLite + chain + optional encryption)
- ClawX events (JSONL + chain per tenant/mission)
- evidence bundles (files + digests + standalone verifier)

## What is not durable / not distributed

The mission object and the worker are Python processes. There is no cross-host queue, no consensus, no leader
election and no exactly-once remote effect. A task is at-least-once with a dedupe key; the runtime reconciles
against a local artifact. See `LONG_HORIZON_RUNTIME.md` and `LIMITATIONS_AND_UNVERIFIED_CLAIMS.md`.

## Default safety

- ClawX API: **off** unless `CLAWX_READ_TOKEN` is set; ingestion also needs `CLAWX_INGEST_TOKEN`.
- Proactive scheduler: **off** unless constructed with `enabled=True`.
- Production mission profile: refuses without an E62 gate.
- Sandbox: E64 bubblewrap, used when configured; the E65 long-run harness is synthetic and in-process.
- No production deployment in E65.
