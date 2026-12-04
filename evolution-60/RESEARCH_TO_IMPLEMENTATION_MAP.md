# Research to implementation

_Generated 2026-11-13T02:59:55Z from the implementation in this repository. Tests: `python3 -m pytest -q tests/test_evolution60_commit.py tests/test_evolution60_live.py tests/test_causal_authority_product.py tests/test_evolution57_causal.py` (run in `/root/e60-venv`, which has `psycopg`)._

| concept | implementation | evidence |
|---|---|---|
| authority witness | `witness.py` | signature + hash id + five separate properties |
| commit-time authorization | `witness.evaluate` | 9 live scenarios; 14 tests |
| dependency freshness | dependency version/digest/max-age; file helper | `dependency_change`, file test |
| optimistic concurrency | resource version inside the transaction | SQLite/PG CONFLICT tests |
| single-use | nonce table + transaction | replay live + test |
| causal lineage | E57 graph + `impact()` | 8 domain scenarios |
| offline evidence | `e60_offline_verify.py` | live bundle verified; tamper detected |
Not implemented: workflow replay, browser/payment, hardware attestation, independent validator network.
