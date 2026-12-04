# Causal evidence and commit receipts

_Generated 2026-11-13T02:59:55Z from the implementation in this repository. Tests: `python3 -m pytest -q tests/test_evolution60_commit.py tests/test_evolution60_live.py tests/test_causal_authority_product.py tests/test_evolution57_causal.py` (run in `/root/e60-venv`, which has `psycopg`)._

A receipt (`cain60.commit.receipt.v1`) binds witness id/digest, decision, operation digest, resource, resource version
before/after, result digest, adapter, timestamp and nonce, signed by the boundary key.

Stages separated: INTENT (operation), AUTHORITY (witness), ELIGIBILITY (typed checks), COMMIT (receipt),
OBSERVATION (E57 observer when used), RESULT (state digest), VERIFICATION (offline verifier).

Offline verifier: `platform-gateway/routers/e60_offline_verify.py`; imports no CAIN code; requires pinned authority
and boundary keys. It detects a changed witness, changed operation, false ALLOW, forged receipt and bundle tamper.
It cannot prove an external effect or sensor truth.
