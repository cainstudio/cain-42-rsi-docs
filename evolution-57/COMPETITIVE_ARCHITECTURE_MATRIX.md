# Competitive architecture matrix

Basis: each project's README / each paper's abstract (2026-11-12), and E57's own code and tests. **No external project was executed against our scenarios**, so this is a feature comparison, not a security comparison, and it claims no superiority.

| Capability | AGT | Pipelock | CPEX | AAP | SINT | TrapDefense | Vaikora Guard | E57 (this repo) |
|---|---|---|---|---|---|---|---|---|
| Enforcement point | in-process hooks | network proxy | reference monitor pipeline | credential broker | policy gateway | Envoy gateway | advisory MCP server | engine + transactional commit boundary |
| Delegation attenuation | stated | — | `delegate(...)` per route | conformance fixtures | delegation chain in token | task delegation | — | per-hop signed, re-verified at every use and commit |
| Task-wide trajectory state across agents | not stated | — | session taint | — | — | — | — | yes (state keyed by task) |
| Information-flow / aggregation | not stated | content scanning | taint + redaction | — | — | PII inspection | — | label lattice + aggregation rules + tenant separation |
| Revalidation at commit, same transaction as effect | not stated | — | post-invocation phase | — | revocation check | one-time approval | — | yes (SQLite `BEGIN IMMEDIATE`) |
| Signed evidence verifiable offline | tamper-evident records | signed receipts (offline) | audit log | signed audit log | hash-chained ledger | sanitized evidence | SHA-256 audit chain | signed hash-linked DAG + 2 independent verifiers |
| Observed effect vs claim | — | explicitly out of scope | — | — | after-action evidence | — | — | separate observer process (CAIN-operated) |
| Physical constraints | — | — | — | — | yes (velocity, geofence) | — | — | simulation only |
| Maturity | production-oriented, large | v3.8 | 0.3 | draft | 0.2 | preview | small | pre-production research code |

Where E57 differs (not "is better"): the combination of task-scoped cross-agent state with a commit boundary that re-runs the full chain, approval, resource-version and trajectory/flow checks inside the effect's own transaction, plus per-hop signed lineage verified by two separate implementations. Where E57 is weaker: no network-level mediation (Pipelock/TrapDefense), no production framework integrations (AGT), no credential brokering (AAP), single-node SQLite store, no independent observer.

What CAIN should adopt instead of inventing: AuthZEN request/decision shapes for the PDP API, Cedar or OPA as an optional PDP behind `policy.py`, Biscuit-style offline attenuation for tokens crossing organizations, SPIFFE IDs for agent workload identity, in-toto/Sigstore for releases (E56). Features not to copy: advisory "ask the policy server" designs (Vaikora pattern) that rely on agent cooperation.
