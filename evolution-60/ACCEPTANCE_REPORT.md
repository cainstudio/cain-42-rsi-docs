# E60 acceptance report

_Generated 2026-11-13T02:59:55Z from the implementation in this repository. Tests: `python3 -m pytest -q tests/test_evolution60_commit.py tests/test_evolution60_live.py tests/test_causal_authority_product.py tests/test_evolution57_causal.py` (run in `/root/e60-venv`, which has `psycopg`)._

Gate counts: PASS 25 / PARTIAL 3 / BLOCKED 3 / NOT_TESTED 1.

| gate | status | evidence |
|---|---|---|
| G1 baseline | PASS | FORENSIC_BASELINE + repository inspection |
| G2 current flow | PASS | CURRENT_AUTHORITY_ARCHITECTURE |
| G3 competitive research | PARTIAL | sources not re-read this session |
| G4 graph schema | PASS | E57 + product |
| G5 reconstruction | PASS | `verify_graph`, bundle verifier |
| G6 witness | PASS | 14 tests |
| G7 exact operation | PASS | payload_swap → REPLAN |
| G8 commit engine | PASS | 9 live scenarios |
| G9 expiration | PASS | expired → EXPIRED |
| G10 revocation | PASS | revoked → REVOKED |
| G11 dependency freshness | PASS | dependency_change → STALE_DEPENDENCY |
| G12 resource version | PASS | resource_change → CONFLICT |
| G13 attenuation | PASS | E57 depth tests |
| G14 handles evaluated | PASS | CAUSAL_HANDLE_SPEC; no redundant handle added |
| G15 single-use replay | PASS | replay test + nonce table |
| G16 PostgreSQL | PASS | real PG 16.15, 4-way race |
| G17 SQLite | PASS | 8-way race |
| G18 additional adapter | PASS | local Git commit adapter |
| G19 receipts | PASS | receipt verification |
| G20 offline verify | PASS | live bundle verified |
| G21 tamper | PASS | live tamper rejected |
| G22 durable workflow | BLOCKED | Temporal/Restate/DBOS absent |
| G23 multi-agent | PASS | E57 + impact |
| G24 adversarial reproducible | PASS | live + tests |
| G25 formal models | PARTIAL | E57 Z3 7/7; P11/P12 not modelled |
| G26 regression | PASS | 51 targeted tests pass; full 2k-suite not run |
| G27 unavailable behavior | PASS | UNKNOWN/ERROR never ALLOW |
| G28 public docs | PARTIAL | reconciliation written; sites not all updated |
| G29 HF demo | BLOCKED | not updated |
| G30 independent requirements | PASS | OPEN_SOURCE_PROTOCOL |
| G31 performance | PASS | bench artifact |
| G32 final report | PASS | this file |

Grades: CAG B+, Authority Witness B, commit-time B+, capability lifecycle B, stateful handles C, dependency
freshness B-, DB commit B+, MCP hosted enforcement C-, browser F, coding C (local Git only), multi-agent B, durable
workflows F, distributed consistency C, revocation B, evidence B+, offline verification B+, formal C+, adversarial
B-, open source C, interoperability C, performance B, production readiness F, independent validation F.

Highest-priority tasks: (1) hosted `/mcp` full gate; (2) publish self-hosted appliance; (3) one durable workflow
engine; (4) browser/payment sandbox; (5) external validator/witness; (6) full regression suite; (7) independent
review; (8) PostgreSQL connection pool; (9) dependency service for Git/DB/browser; (10) TLA+ model of witness/commit.

Serious security weaknesses: no independent validator domain; hosted tool path; revocation propagation; key custody;
no browser/payment adapter. Serious architectural weaknesses: vendor-operated quorum; no workflow integration; no
independent observer; no standard handle lifecycle; public claims broader than deployment.
