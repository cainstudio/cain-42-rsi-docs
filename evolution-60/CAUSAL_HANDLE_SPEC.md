# Causal handles vs stateless witnesses

_Generated 2026-11-13T02:59:55Z from the implementation in this repository. Tests: `python3 -m pytest -q tests/test_evolution60_commit.py tests/test_evolution60_live.py tests/test_causal_authority_product.py tests/test_evolution57_causal.py` (run in `/root/e60-venv`, which has `psycopg`)._

E60 evaluated a stateful causal handle and did **not** add one. The existing mechanism is a signed, short-lived
witness plus a durable single-use nonce table (`e60_nonces`), with the resource version checked inside the
transaction.

| property | stateless witness + nonce | stateful handle |
|---|---|---|
| storage | nonce row + resource row | handle row + lifecycle |
| revocation | epoch/deny-list | handle state update |
| latency | measured here | additional read/write |
| recovery | DB is the source of truth | handle store is another failure domain |
| transfer | bound to principal/agent in the witness | must enforce holder |

A handle is justified only if a future adapter needs delegation transfer, multi-use budgets or a lifecycle the
witness cannot express. No such need was demonstrated here, so none was added.
