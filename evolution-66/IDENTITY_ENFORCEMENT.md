# Identity Enforcement

Implementation: `governance.py`, `kernel.py`, `childauth.py`, E62 `cain/enforcement_fabric/`.
Tests: production-profile tests, child-grant tests.

## Three layers

| Layer | Enforced | Scope |
|---|---|---|
| Mission identity | yes | operation agent must equal contract agent |
| Child identity | yes | signed grant, per-operation authorization |
| Workload identity (E62) | structural only | gate required for production profile; real issuer registry not exercised |

## Production profile

`MissionAuthority.production(e62_gate=...)` requires `pre_authorize`; `MissionAuthority(require_identity=True)`
raises without it. `GovernedRuntime` refuses a production-profile mission without a production-ready authority
(`IDENTITY_GATE_REQUIRED`).

Tests prove the refusal paths with a structurally valid gate double. They do **not** prove a real credential,
issuer registry, delegation chain or revocation store. G62 is PARTIAL.

## Child authorization

`ChildAuthority` signs grants with the mission authority key. Children cannot mint grants. Each operation is
bound to mission/capability/parameters/resource and counted. Revocation and expiry fail closed.

## Commit-time revalidation

The runtime asks for a fresh decision per step. A resumed mission revalidates checkpoint, contract identity and
authority before execution. Expired/revoked authority is non-executable.

## Not done

- Real `PinnedIssuerCommit` populated with issuer keys.
- Real identity registry / delegation records / revocation store exercised with the long-run runtime.
- E62 permit propagation from AOS child operations.
- SPIFFE/OIDC identities for each worker.

Until those exist, do not claim end-to-end workload identity.
