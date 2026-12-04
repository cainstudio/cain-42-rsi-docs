# Adversarial test report

_Generated 2026-11-13T02:59:55Z from the implementation in this repository. Tests: `python3 -m pytest -q tests/test_evolution60_commit.py tests/test_evolution60_live.py tests/test_causal_authority_product.py tests/test_evolution57_causal.py` (run in `/root/e60-venv`, which has `psycopg`)._

Live scenarios (all on `https://cainstudio.online`, artifact `artifacts/evolution-60/live_proof.json`):

| scenario | expected | actual |
|---|---|---|
| valid | ALLOW_COMMIT | ALLOW_COMMIT |
| expired | EXPIRED | EXPIRED |
| revoked | REVOKED | REVOKED |
| policy change | REAUTHORIZE | REAUTHORIZE |
| resource change | CONFLICT | CONFLICT |
| dependency change | STALE_DEPENDENCY | STALE_DEPENDENCY |
| approval withdrawn | HOLD_FOR_APPROVAL | HOLD_FOR_APPROVAL |
| payload swap | REPLAN | REPLAN |
| replay (2nd use) | refused | refused |
| offline bundle | VERIFIED | VERIFIED |
| tampered bundle | rejected | rejected |

Result: **13 passed / 0 failed**. Unit/integration: 14 witness/adapter tests (including
real PostgreSQL and local Git), 4 live API tests, 12 CAG product tests, 21 E57 tests.

Not tested: browser/page change, real payment, workflow retry/replay, network partition, worker crash after commit,
independent observer, hardware. Utility/false-denial measurement is limited to these scenarios.
