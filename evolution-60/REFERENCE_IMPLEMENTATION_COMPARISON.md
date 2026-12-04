# Reference implementation comparison

_Generated 2026-11-13T02:59:55Z from the implementation in this repository. Tests: `python3 -m pytest -q tests/test_evolution60_commit.py tests/test_evolution60_live.py tests/test_causal_authority_product.py tests/test_evolution57_causal.py` (run in `/root/e60-venv`, which has `psycopg`)._

| property | SQLite adapter | PostgreSQL adapter | local Git adapter |
|---|---|---|---|
| transaction boundary | `BEGIN IMMEDIATE` | `SELECT ... FOR UPDATE` in a transaction | parent commit check + `git commit` |
| concurrency test | 8 threads, exactly 1 winner | 4 threads, exactly 1 winner | changed-parent refusal |
| stale authority | version mismatch → CONFLICT | same | parent mismatch → CONFLICT |
| receipt | Ed25519, version before/after | same | same, result = commit hash |
| limit | one host/file | connection per commit in this test (p50 ~60 ms) | local repo only; no push/remote |
| external effect proof | none | none | none |
