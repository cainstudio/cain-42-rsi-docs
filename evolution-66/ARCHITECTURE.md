# Architecture — E66

E66 extends the E65 runtime with hierarchical planning, per-child authorization, specialist workers,
independent high-risk verification, real HTTP provider adapters, a supervisor, a v3 evidence bundle and a
ClawX command center. It adds no moat and no new service tier.

## New modules

| Module | Role |
|---|---|
| `mission_graph.py` | hierarchical nodes, dependency graph, critical path, invalidation, completion |
| `childauth.py` | signed child grants, attenuation, per-operation authorization, replay/expiry/revocation |
| `workers.py` | specialist identities, concurrency, replacement, collusion/conflict detection, aggregation |
| `providers.py` | real HTTP provider adapters, credentials, retries, rate limits, cost, structured output, explicit class |
| `highrisk.py` | risk tiers, approval requirements, independent verification, self-verification refusal |
| `daemon.py` | mission supervisor: detect/propose/act only with external authorizer |
| `evidence66.py` | bundle v3 |
| `invariants66.py`, `check66.py` | 26 invariants + Z3 |
| `lab66.py` | 100 adversarial/failure scenarios |
| `benchmark66.py` | 240-run comparison + graph + specialists + local HTTP adapter |
| `scripts/evolution66/verify_e66_offline.py` | standalone v3 verifier |

## Changed

- `clawx.py`: PLAN/RISK events, search, completion %, elapsed, plan, risks, deliverables.
- `clawx-site/server.py`: admin token, demo flag, search query, RBAC for read/ingest.
- `clawx-site/missions.html|js|css`: command center sections, polling with reconnect, demo banner.
- `scripts/evolution65/verify_e65_offline.py`: accepts v3 manifests for base checks.

## Execution path

```
mission contract
  → MissionGraph (decompose, critical path, dependencies)
  → PlanRegistry (versions/amendments)
  → MissionAuthority (deterministic ALLOW)
  → ChildAuthority (per-child, per-operation grant)
  → SpecialistPool (identity, budget, concurrency)
  → handler / capability
  → HighRiskGate + IndependentVerifier (tier ≥ 2)
  → journal + memory + ClawX stream
  → evidence bundle v3 → offline verifier
  → MissionSupervisor (disabled by default; external authorizer to act)
```

## Default safety

- Real providers only if credentials/endpoints are configured; no silent mock.
- Supervisor off; actions need an authorizer that is not the agent.
- Production-profile missions refuse without the E62 gate.
- ClawX API off unless a token is set; production tokens unset; demo labelled.
- No production deployment.

## Limits

Single host, single-writer SQLite, no parallel process execution, no per-worker OS isolation, no real provider,
no real issuer registry, no off-host anchor. See `LIMITATIONS_AND_UNVERIFIED_CLAIMS.md`.
