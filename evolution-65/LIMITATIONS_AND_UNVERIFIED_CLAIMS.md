# Limitations and Unverified Claims — Evolution 65

If a statement is not supported by code and an executed result in `artifacts/e65/`, it is not claimed.

## Resolved or improved in E65

| E64 item | E65 |
|---|---|
| No durable task queue | SQLite queue with leases, dedupe, retries, dead letters |
| Crash between effect and record | intents + reconciliation (E64) used by the runtime; long-run re-leases |
| Optional identity by accident | `require_identity` / `production()` profile; runtime refuses production missions without a gate |
| No mission intelligence snapshot | deterministic `MissionIntelligence` separating observed/hypothesis/verified |
| No plan versioning or drift | `PlanRegistry`, contract amendments, lexical drift detector |
| No ClawX bridge | classified event stream, authenticated API, mission UI, tenant isolation, tests |
| v1 evidence bundle | v2 with plans, decisions, checkpoints, memory, resources, ClawX and completion determination |
| 34-attack lab | 68 scenarios |
| 22 E63 invariants | 20 E65 invariants (the E65 set is the operative one) |

## Not implemented

| Area | Reality |
|---|---|
| Actual 1h/24h/72h/168h runs | BLOCKED; never executed for that elapsed time |
| 720/1,000/10,000-hour missions | ACCELERATED virtual clock only; not elapsed hours |
| Real model provider | BLOCKED; mock only |
| Off-host evidence anchoring | BLOCKED; local separate directory only |
| End-to-end E62 identity | PARTIAL; gate double, no real issuer registry |
| Per-child operation authorization | absent; delegation envelope only |
| Independent high-risk verification | not enforced by the runtime |
| Collusion detection | absent |
| Parallel execution | sequential |
| Automatic planning / alternative search | caller-supplied plan; no planner |
| Proactive daemon | library + disabled scheduler; no process |
| Cross-process/multi-host queue | single-host SQLite, single-writer |
| Remote-effect reconciliation | local artifacts only |
| Real process kill / host reboot orchestration | simulated as an interruption |
| Monetary cost accounting | no real spend; mock provider cost only |
| Memory encryption of access log/index | content and provenance only |
| Retention enforcement | stored field, no scheduler |
| Semantic retrieval | lexical only |
| Physical agents | none; safety boundary documented |
| Production deployment | not deployed |
| Third-party audit | none |

## Claims that must not be made

- "Ran a 10,000-hour mission." It advanced a virtual clock for 10,000 hours in under a second.
- "24/72/168-hour soak passed." Not run.
- "Production identity enforcement." The gate is not exercised end-to-end.
- "Off-host anchored." No authorized destination.
- "Multi-model." No real provider.
- "ClawX live in production." The bridge is local and off unless tokens are configured.
- "Continuous/proactive agents running." No daemon.
- "All 75 integrated." 74 adapter-executable, 11 exercised in missions.
- "The agent learns / improves weights." A skill record can be deployed; no training.
- "Secure multi-agent swarm." No per-child operation auth, no collusion model.
- "Enterprise/production performance." No production latency numbers.

## Known weak points a reviewer should probe

1. `MissionIntelligence` is a projection; it does not detect drift by itself.
2. `GoalDriftDetector` is bag-of-words; an off-mission step using mission vocabulary passes.
3. ClawX uses one shared read token per deployment; no per-user accounts or scopes.
4. ClawX event `data` can contain arbitrary non-sensitive content; redaction is key-based.
5. The queue dedupe key is caller-supplied; two different keys for the same logical step are two tasks.
6. `adopt()` can re-lease a task after a restart; it does not verify the previous worker is dead.
7. The long-run harness's "engine" is a synthetic journal append, not a real capability call.
8. `verify_e65_offline.py` trusts the manifest; a consistent rewrite passes locally.
9. The E62 gate double in tests has the shape but performs no identity check.
10. Production profile is opt-in per mission contract; a caller who writes `development` still gets the old path.
11. No notification/escalation channel for PAUSED/SUSPENDED missions.
12. The 68-scenario lab is in-process and does not fuzz the sandbox or the HTTP server beyond auth cases.

## Environment

Python 3.14.4, SQLite stdlib, cryptography 50.0.2, Z3 5.1.0, bubblewrap available (E64 probes).
Single host. No model credentials. No authorized off-host evidence destination.
