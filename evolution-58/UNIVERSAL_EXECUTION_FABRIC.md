# Universal execution fabric

_Generated from `artifacts/evolution-58/report.json` (2026-11-12T18:49:44Z, git 2ed3038756, host vultr, Python 3.14.4, Terraform v1.16.4, git version 2.53.0, postgres:16-alpine (disposable, tmpfs))._

Reproduce: `python3 scripts/evolution58/run.py --start-pg   # interpreter needs psycopg 3 + cryptography; docker, terraform, git`

`cain/execution_fabric/fabric.py`. Request schema `cain58.execution-request.v1` (strict: unknown fields, missing
fields, non-qualified operations, wrong schema version and unparsable expiry are refused).

AGENT PROPOSES → E57 engine authorizes (delegation chain, trajectory, information flow, approval) → fabric PREPARES
(E57 revalidation, token consumed, one prepare per action node) → ADAPTER hands a `CommitAuthorization` to the
protected system → PROTECTED SYSTEM COMMITS (its own boundary re-checks) → COMMIT/EFFECT nodes → OBSERVER.

Adapters never hold signing keys (`register` refuses an adapter with `key`/`sign`). Approval flow:
`execute()` returns `REQUIRE_APPROVAL` with the action node; the human approves that node; `execute_approved()`
finishes it only if the request digest is unchanged.

| adapter | enforcement point | file |
|---|---|---|
| postgres | inside PostgreSQL (row + deferred commit trigger) | `pg.py`, `adapters.py` |
| git | pre-receive hook in the protected repository | `infra.py` |
| terraform | adapter process + terraform stale-plan check | `infra.py` |
Not built: HTTP APIs, shell, Kubernetes, browser, financial and physical adapters.
