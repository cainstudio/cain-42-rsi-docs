# Database commit boundary

_Generated 2026-11-13T02:59:55Z from the implementation in this repository. Tests: `python3 -m pytest -q tests/test_evolution60_commit.py tests/test_evolution60_live.py tests/test_causal_authority_product.py tests/test_evolution57_causal.py` (run in `/root/e60-venv`, which has `psycopg`)._

SQLite: `BEGIN IMMEDIATE`, read version, evaluate, insert nonce, write item, sign receipt, commit. 8 concurrent
threads with one witness produce exactly one committed row.

PostgreSQL 16.15: `SELECT version ... FOR UPDATE` inside a transaction, evaluate, insert nonce, upsert item, insert
receipt, commit. 4 concurrent threads produce exactly one winner. Revocation-before-commit and replay are refused.

Race window: the authorization check and the write share the store transaction. An external system that does not
share this transaction is **not** covered; the adapter cannot make a remote effect atomic. The receipt proves the
local store's write, not the remote effect.

Benchmark (one host): SQLite commit p50 4.272 ms / p95 8.821 / p99 12.274; PostgreSQL (connection per commit, no
pool) p50 59.682 / p95 156.231 / p99 271.858. A production adapter must pool connections; that was not optimized
here.
