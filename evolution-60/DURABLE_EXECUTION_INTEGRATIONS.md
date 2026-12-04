# Durable execution integrations — BLOCKED

_Generated 2026-11-13T02:59:55Z from the implementation in this repository. Tests: `python3 -m pytest -q tests/test_evolution60_commit.py tests/test_evolution60_live.py tests/test_causal_authority_product.py tests/test_evolution57_causal.py` (run in `/root/e60-venv`, which has `psycopg`)._

Temporal, Restate and DBOS are not installed in this environment; `temporalio` is absent. No adapter was written,
because an adapter that cannot be run would be a stub.

Required behavior for any future adapter: a retry does not inherit expired authority; a resumed workflow re-evaluates
the witness; a replayed history cannot re-create a consumed nonce; an activity result is bound to the workflow and
causal parent. The E60 witness/nonce design is compatible, but compatibility is not an integration.
