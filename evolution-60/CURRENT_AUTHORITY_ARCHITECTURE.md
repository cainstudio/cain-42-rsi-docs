# Current authority architecture

_Generated 2026-11-13T02:59:55Z from the implementation in this repository. Tests: `python3 -m pytest -q tests/test_evolution60_commit.py tests/test_evolution60_live.py tests/test_causal_authority_product.py tests/test_evolution57_causal.py` (run in `/root/e60-venv`, which has `psycopg`)._

```
principal -> task -> grant -> delegation chain -> action -> approval -> decision -> commit boundary -> receipt
                                      \-> dependencies (version/digest/max-age)
```

- **Authority lineage** is the E57 signed, hash-linked graph (`cain/causal_authority/`). Revocation marks a node and
  every descendant; a pending action whose chain contains it cannot commit.
- **Authority Witness** (`cain60.authority.witness.v1`) binds principal, agent, organisation, task, exact operation,
  resource, canonical parameters, policy digest/epoch, capability, parent authorization, dependency versions,
  approval, authority/revocation epochs, resource version, expiry, nonce, sequence and graph root.
- **Commit-time engine** re-evaluates five properties separately: authentic, authorized, fresh, eligible, committable.
  It returns typed results, not a boolean: `ALLOW_COMMIT`, `DENY_COMMIT`, `REAUTHORIZE`, `REPLAN`,
  `HOLD_FOR_APPROVAL`, `CONFLICT`, `STALE_AUTHORITY`, `STALE_DEPENDENCY`, `REVOKED`, `EXPIRED`, `UNKNOWN`, `ERROR`.
- **Durable adapters** perform the decision and the write in one transaction (SQLite `BEGIN IMMEDIATE`; PostgreSQL
  `SELECT ... FOR UPDATE`; local Git parent-commit check). The receipt binds witness digest, operation digest,
  resource, before/after versions and result digest.
- **Evidence** is a signed bundle verified by `platform-gateway/routers/e60_offline_verify.py`, which imports no CAIN
  code.

What this does **not** establish: that an external system observed the write, that a measurement is true, or that the
validators are independently operated. A signature proves a key signed data.
