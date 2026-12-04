# Distributed consistency

_Generated 2026-11-13T02:59:55Z from the implementation in this repository. Tests: `python3 -m pytest -q tests/test_evolution60_commit.py tests/test_evolution60_live.py tests/test_causal_authority_product.py tests/test_evolution57_causal.py` (run in `/root/e60-venv`, which has `psycopg`)._

PBFT agreement is a decision about a governance record. It is not a database commit and does not prove an external
effect. The four validators are vendor-operated on Vultr under one administrative account: geographic separation,
not an independent failure domain.

E60's commit boundary is the database transaction (SQLite/PostgreSQL) or the local Git parent check. A quorum
certificate cannot make a stale resource version current, and a database receipt cannot prove a remote system
observed the change. Failure tests cover revocation, resource change, duplicate/replay, concurrent writers and
adapter errors; partition and multi-region database failover were not tested.
