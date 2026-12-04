# Identity Enforcement

Implementation: `governance.py`, `childauth.py`, `fleet.py`, E62 boundary.

## Enforced now

- Mission identity: the acting agent must match the contract.
- Child identity: every worker has a distinct id and a signed grant; operations are checked.
- Worker process identity: the parent records a pid and rejects a registration that never arrives; a worker
  cannot claim another worker's grant path.
- Commit-time: the parent authorizes before dispatch; the worker re-checks before running.

## Production profile

`MissionAuthority.production(e62_gate=...)` requires an E62 gate; `require_identity=True` raises without one.
`GovernedRuntime` refuses production-profile missions without a production-ready authority.

## Still PARTIAL

A real `PinnedIssuerCommit`, identity registry, delegation records and revocation store were not populated and
exercised end-to-end. Tests use a structurally valid gate double. Unknown/expired/revoked identities fail closed
in the mission authority; this is not the same as real workload identity verification.

## Not done

- SPIFFE/OIDC workload identity per worker process.
- E62 single-use permit propagation to worker operations.
- Hardware attestation.
- Cross-host workload identity.

Do not claim end-to-end issuer-backed identity.
