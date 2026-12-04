# Identity and Authority

Implementation: `cain/aos/governance.py`, `kernel.py`, optional `cain/enforcement_fabric/`.
Tests: `test_production_authority_requires_gate_*`, E62 suites.

## Three levels

| Level | Enforced | What it checks |
|---|---|---|
| Mission identity binding | yes | operation agent must equal the contract agent |
| Deterministic decision | yes | allowlist, revocation hook, approvals, budget, operation digest, expiry |
| Workload identity (E62 gate) | when configured | pinned issuer, credential, delegation, revocation, caller assertion, single-use permit |

## Production profile (E65)

```python
MissionAuthority.production(e62_gate=gate, revocation=view)
```

- raises if `gate` is missing or lacks `pre_authorize`;
- `require_identity=True`;
- `production_ready` is true only with a gate;
- `GovernedRuntime` refuses a mission whose contract says `execution_policy.profile == "production"` unless the
  authority is production-ready (`IDENTITY_GATE_REQUIRED`).

This closes the E64 "optional by accident" gap structurally: the insecure configuration must now be chosen
explicitly, and a production mission cannot use it.

## Still PARTIAL

A real E62 `EnforcementGate` was not constructed end-to-end in E65. That requires:

- a `PinnedIssuerCommit` with issuer keys;
- a populated identity registry and delegation records;
- a `BoundaryStore` with revocation state;
- caller assertions signed by the acting agent.

Until that is wired and exercised against the long-run runtime, G36 remains PARTIAL. The test uses a
structurally valid gate double to prove the refusal path, not an identity check.

## Revalidation

The runtime asks for a fresh decision per step. A resumed mission re-checks the checkpoint, contract identity and
authority before running. Expired/revoked authority returns a non-executable decision; the mission suspends.

## Correct public sentence

> Mission-level authorization is deterministic and enforced. A production profile refuses to construct without
> the E62 identity gate, and a production mission cannot run without it. End-to-end workload identity with a
> real issuer registry has not yet been exercised, so the identity boundary is PARTIAL.
