# E61 Distributed Failure Model

`cain/identity_federation/failure_model.py` runs 13 local deterministic scenarios. It separates
authentication, authorization, revocation, enforcement and evidence availability.

| Scenario | Decision | Executed |
|---|---|---|
| baseline | ALLOW_COMMIT | yes |
| identity registry outage | DENY | no |
| federation gateway outage | DENY | no |
| revocation service outage | DENY | no |
| evidence store outage | DENY | no |
| clock skew beyond credential life | DENY | no |
| credential rotation during partition | DENY | no |
| replayed identity event / nonce | DENY | no |
| delayed revocation before effective time | ALLOW_COMMIT | yes |
| delayed revocation after effective time | DENY | no |
| partial federation recovery | DENY | no |
| concurrent organization suspension | DENY | no |
| stale/forged trust anchor | DENY | no |

Full output: `artifacts/e61/failure_matrix.json`.

## What was not exercised

Real network partitions, a real external IdP outage, a multi-host federation gateway, multi-region PBFT
interaction and hardware failure. The wrappers are deterministic code, not network emulation.

PBFT consensus does not make an external IdP, DNS, SPIRE server or third-party database Byzantine fault
tolerant. Replicated CAIN state is not independent identity verification.
