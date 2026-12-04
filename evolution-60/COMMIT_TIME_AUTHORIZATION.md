# Commit-time authorization

_Generated 2026-11-13T02:59:55Z from the implementation in this repository. Tests: `python3 -m pytest -q tests/test_evolution60_commit.py tests/test_evolution60_live.py tests/test_causal_authority_product.py tests/test_evolution57_causal.py` (run in `/root/e60-venv`, which has `psycopg`)._

Order at the durable boundary: load witness → verify signature/id → compare exact operation → check scope → expiry →
revocation epoch/ids → policy digest+epoch → resource version → approval → dependencies → nonce → write → receipt,
all inside one transaction.

Typed outcomes: `ALLOW_COMMIT`, `DENY_COMMIT`, `REAUTHORIZE`, `REPLAN`, `HOLD_FOR_APPROVAL`, `CONFLICT`,
`STALE_AUTHORITY`, `STALE_DEPENDENCY`, `REVOKED`, `EXPIRED`, `UNKNOWN`, `ERROR`.

Fail-closed rules: missing state → UNKNOWN; evaluator exception → ERROR; unknown never becomes ALLOW. The evaluator
records every check with its detail, so a denial is auditable.

CLI/API: `POST /api/v1/commit-governance/demo`, `GET /status`, `GET /bundle/{id}`, `GET /verify.py`.
