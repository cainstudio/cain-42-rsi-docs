# Dependency freshness

_Generated 2026-11-13T02:59:55Z from the implementation in this repository. Tests: `python3 -m pytest -q tests/test_evolution60_commit.py tests/test_evolution60_live.py tests/test_causal_authority_product.py tests/test_evolution57_causal.py` (run in `/root/e60-venv`, which has `psycopg`)._

Each witness dependency carries id, kind, version, digest and max_age_s. The commit state carries the current
version, digest and observation time. A mismatch or an age above max_age returns `STALE_DEPENDENCY`.

Implemented: file dependency helper (`file_dependency`, `dependency_value`) using SHA-256 + mtime, and resource
version checks for SQLite/PostgreSQL/Git. Tested by `dependency_change` live and the file test.

Not implemented: a Git branch watcher, database row dependency reader, browser page/ETag witness, or a generic
dependency service. A timestamp alone is not accepted as proof of freshness.
