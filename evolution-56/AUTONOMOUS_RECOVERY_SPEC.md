# Bounded recovery

Code: `cain/assurance/e56/recovery.py`.

State machine: DETECTED → DIAGNOSED → AUTHORIZED | REFUSED → RECOVERING → VERIFYING → RECOVERED, with bounded RETRY → ESCALATED → SAFE_SHUTDOWN. Illegal transitions raise. Every state is an Ed25519-signed, hash-chained evidence record.

Rules: a playbook containing a weakening action (`disable_authentication`, `skip_signature_verification`, `allow_on_error`, `extend_capability_ttl`, `lower_quorum`, `clear_revocations`, `restore_authority_snapshot`, `trust_unverified_peer`, `resign_evidence`) is refused before anything runs. The requester must hold the playbook's role. **RECOVERED requires the verification step to pass**; a process that restarts but fails its probes is escalated and shut down.

Scenarios (all executed):
| Scenario | Expected |
|---|---|
| corrupted Merkle index | rebuilt from the log, accepted only if the root equals the signed checkpoint |
| corrupted log record | cannot match the signed checkpoint → ESCALATED → SAFE_SHUTDOWN (never re-signed) |
| invalid configuration | unsigned or weakening config rejected, last-known-good kept |
| failed adapter | circuit opens after 3 failures, every call DENY, closes after a good call |
| resource exhaustion | bounded queue sheds load with DENY, never ALLOW |
| federation store unavailable | every cross-org call DENY |
| SIGKILLed instance | restarted and re-probed → RECOVERED |
| SIGKILLed instance on a broken release | restarts fail probes → SAFE_SHUTDOWN |
| weakening / unauthorized playbook | REFUSED |

Not covered: failed governance nodes of the live cluster, interrupted multi-host deployments, incomplete replication.
