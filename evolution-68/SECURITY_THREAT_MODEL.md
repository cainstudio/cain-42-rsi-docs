# Security Threat Model — E68

## New surfaces

- 1,000 pre-fork worker processes (same UID, shared filesystem).
- SSH remote worker and SSH evidence anchor.
- Scheduler/backpressure and host registry.
- Durable evidence store (SQLite + object files).
- Public demo API (read-only, flag-gated).

## Controls

| Threat | Control | Residual |
|---|---|---|
| Worker impersonation | signed grant, child id, pid | authority key compromise |
| Credential leakage to forked worker | env scrubbed in child before loop | same-UID process could read parent memory/files |
| Remote worker exfiltration | only grant + public key sent; no keys/DB | replica host is same operator |
| Unbounded spawning | hard `max_workers`, workers have no fleet API | multiple parents |
| Task replay | operation digest seen set | grant replay before revocation |
| Scheduler starvation | least-loaded placement, backpressure | head-of-line on slow worker |
| Evidence tamper | chain digest, file hashes, bundle verifier | manifest rewrite |
| Tenant leak | every query filters tenant | shared tokens |
| Artifact overwrite | content-addressed path, 0444 | root can chmod |
| Anchor substitution | signature + remote chain | attacker with both hosts |
| Public demo abuse | flag default off, fixed tenant, read-only | flag misconfiguration |
| Host reboot | none | BLOCKED |
| Compromised scheduler | no authority to grant; children need grants | parent compromise |

## Honest boundaries

- Fork mode is process isolation, **not** a sandbox; bwrap is available for exec workers.
- The remote host is the same administrative domain; anchoring there is durability, not independence.
- The evidence store is local; it does not survive host loss unless backed up or anchored.
- No third-party audit.


## Fabric extension threats tested

Forged, expired and replayed grants; capability and side-effect escalation; operation budget exhaustion; delegation
without DELEGATE; malicious artifact; result for another task; duplicate result; forged completion without a ticket;
worker kill and reassignment; coordinator restart; evidence tamper, deletion and event-chain tamper; memory
authority; ClawX tenant isolation and chain tamper; queue bound. `cain_workforce/lab.py` reports 20/20 blocked.

Not covered: host reboot, kernel compromise, independent provider/tenant collusion, side channels, storage
compromise with the authority key, and third-party red teaming.
