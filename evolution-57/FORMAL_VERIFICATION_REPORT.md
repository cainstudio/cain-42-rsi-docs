# Formal verification report

_Generated from `artifacts/evolution-57/report.json` (run 2026-11-12T18:43:03Z, git `2ed3038756`, 89.0 s). Re-generate: `python3 -m cain.causal_authority.run && python3 scripts/evolution57/build_reports.py`._

Code: `cain/causal_authority/formal.py`. Labels: Z3 and model-check results are FORMALLY_MODELED; implementation checks are IMPLEMENTATION_TESTED.

| Invariant | Z3 | Assumptions |
|---|---|---|
| I1-commit-requires-current-authorization | PROVED | the boundary's commit predicate is the conjunction implemented in engine.commit, evaluated inside the same transaction as the write |
| I2-no-descendant-exceeds-ancestors | PROVED | each hop is checked against its parent (budget_problems) — chains up to 16 hops |
| I3-prohibited-combination | PROVED | history includes every agent in the task (state keyed by task) |
| I4-revoked-cannot-commit-after-enforcement-point | PROVED | serializable store: revoke and commit transactions are totally ordered |
| I5-effect-has-verifiable-lineage | PROVED | graph.add refuses a node whose parents do not exist; nodes are hash-linked |
| I6-untrusted-content-cannot-create-authority | PROVED | only registered principals/agents sign DELEGATION nodes; content is data |
| I7-failed-verification-never-success | PROVED |  |

Negative controls (a planted bug must produce a counterexample): 4/4 — I1-check-at-authorize-only=bites, I2-check-only-against-root-scope=bites, I3-per-request-only=bites, I4-check-at-authorization-time=bites

Interleaving model check (authorize / revoke at 3 levels / approval expiry / resource change / commit / replay):
PROVED_TO_DEPTH, 2508 states, 4060 transitions, depth 9.

Implementation correspondence (real engine, seeded random traces + real thread races commit-vs-revoke):
120 traces, 0 mismatches; 30 races, 0 violations → **AGREES**.

Limits: I1, I3, I5, I6 are close to definitional — their value is that the implementation tests and negative controls show the code has the modelled shape; I4 assumes a serializable store (SQLite `BEGIN IMMEDIATE`); a proof about a model is not a proof about deployed code. No TLA+ model was written for E57.
