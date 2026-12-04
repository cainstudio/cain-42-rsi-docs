# Policy semantics

_Generated 2026-11-13T02:59:55Z from the implementation in this repository. Tests: `python3 -m pytest -q tests/test_evolution60_commit.py tests/test_evolution60_live.py tests/test_causal_authority_product.py tests/test_evolution57_causal.py` (run in `/root/e60-venv`, which has `psycopg`)._

| stage | required? | unavailable behavior | disclosure |
|---|---|---|---|
| witness signature | required | DENY/UNKNOWN | reason in checks |
| exact operation | required | REPLAN | reason |
| authority scope | required | DENY | reason |
| policy digest/epoch | required | REAUTHORIZE | reason |
| revocation epoch | required | REVOKED | reason |
| resource version | required for versioned stores | CONFLICT | reason |
| approval | required only when bound | HOLD_FOR_APPROVAL | reason |
| dependencies | required when declared | STALE_DEPENDENCY | reason |
| nonce | required | DENY | reason |
| PBFT quorum | not part of the E60 adapter | no implicit allow | not consulted |
| hosted guard stack | restriction-only | refuses on its own rules | not the full commit gate |

No `ALLOWED_DEGRADED` exists in the E60 evaluator. Missing state is UNKNOWN, an exception is ERROR, and neither is
ever converted to ALLOW_COMMIT.
