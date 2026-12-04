# Developer quickstart (E51)

1. `pip install cryptography httpx pytest`
2. Register: `make_identity(framework=..., principal=..., session=...)`.
3. Authenticate: `runtime.authenticator.issue(principal, session)`.
4. Normalize the framework's tool call with the adapter.
5. `adapter.govern(raw, identity, token=token)`.
6. Read `decision` and `result.oracle_verdict`.
7. For HIGH risk, call again with `approval="approver@example.test"`.
8. Verify: `result.unauthorized_changes == []`.

Unauthorized examples return `DENY` and the oracle confirms no state change.
