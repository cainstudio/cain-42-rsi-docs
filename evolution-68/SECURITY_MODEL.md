# Evolution 68 — Security Model

## Trust boundaries

1. **Coordinator** — the only authority. Holds the signing keyring (0600), durable state and mission engine. It is a
   single trust root in this release; compromise of the coordinator is out of scope.
2. **Node agent** — authenticated by a host key pinned by an operator. Holds no authority. It can spawn/kill
   processes and relay frames; it cannot issue, widen, renew or sign a grant, credential or ticket.
3. **Worker** — an OS process with its own Ed25519 identity key generated inside the process, a credential binding
   that key to a worker id/host/role/mission, a signed attenuated grant, and a per-operation ticket. It re-verifies
   everything locally before executing.
4. **ClawX** — a read-only projection. The signed bundle is authoritative; the frontend is never the source of truth.

## Enforcement

- Only `ALLOW` produces a ticket; `DENY`, `EXPIRED`, `REVOKED`, `UNKNOWN`, `ERROR` never do.
- Capability and side-effect sets, operation budgets, delegation depth, expiry and mission state are re-checked per
  operation; replay nonces are persisted.
- Grant renewal is coordinator-driven and cannot widen scope; the worker cannot renew or mint.
- Results must be signed by the worker key, bound to the ticket/task/attempt, and match the artifact digest.
- A producer cannot verify itself; cross-field verification excludes the producer's field.
- Evidence bundles are Ed25519-signed and hash-chained; the offline verifier imports no CAIN code.

## Threats exercised

`cain_workforce/lab.py` 20/20 blocked: forged/expired/replayed grants, capability/side-effect escalation, budget
exhaustion, delegation without DELEGATE, malicious artifact, task substitution, duplicate result, forged completion,
worker kill, coordinator restart, evidence tamper/deletion, event-chain tamper, memory authority, ClawX tenant
isolation/chain tamper, queue bound.

## Not covered

Host reboot, kernel/hypervisor compromise, coordinator key theft, independent provider/tenant collusion, side
channels, storage compromise with the authority key, denial-of-service beyond the in-flight bound, and third-party
red teaming. The fabric is a single trust root, not a Byzantine cluster; it does not make the coordinator Byzantine
fault tolerant.
