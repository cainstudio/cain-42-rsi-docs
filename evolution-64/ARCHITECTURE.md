# Architecture — E64 hardening

E64 does not add a new architecture. It hardens the E63 runtime at the six points where E63 was weak, and adds
the missing operational primitives (encryption, sandbox, anchoring, reconciliation, leases, model proposals).

## New modules

| Module | Role |
|---|---|
| `cain/aos/crypto.py` | AES-256-GCM field encryption, versioned keyring, rotation/revocation |
| `cain/aos/sandbox.py` | bubblewrap mount/network/pid isolation, rlimits, timeout |
| `cain/aos/sandbox_worker.py` | capability worker executed inside the sandbox |
| `cain/aos/sandbox_selftest.py` | probe used to prove what the sandbox blocks |
| `cain/aos/anchor.py` | Ed25519 receipts, signer rotation/revocation, append-only local anchor |
| `cain/aos/intent.py` | execution intent, idempotency key, crash reconciliation |
| `cain/aos/models.py` | provider-neutral model proposals, mock provider, cost accounting |
| `cain/aos/proactive.py` | mission leases and a disabled-by-default scheduler |
| `cain/aos/backup.py` | verified mission-store backup and restore |
| `cain/aos/invariants64.py` | I1–I18 and Z3 lemmas |
| `cain/aos/check64.py` | invariant scenario runner |
| `cain/aos/benchmark64.py` | repeated benchmark with Wilson intervals |

## Changed modules

| Module | Change |
|---|---|
| `cain/aos/model.py` | added `DENIED`, `SUSPENDED`, `RECOVERY_PENDING`, `VERIFICATION_FAILED`; `DENIED` cannot reach `RUNNING`/`COMPLETED` |
| `cain/aos/kernel.py` | `deny_mission`, `suspend`, `mark_recovery_pending`, `mark_verification_failed`, `attach_contract`, resume identity check |
| `cain/aos/journal.py` | optional field cipher; ciphertext bound to `mission:seq` as AAD |
| `cain/aos/memory.py` | optional content/provenance encryption; ciphertext bound to tenant+id |
| `cain/aos/runtime.py` | intent before effect, reconciliation on start, sandbox runner selection |
| `cain/aos/skills.py` | risk, verification timestamp, deployment, independent review, staleness |
| `scripts/evolution63/verify_e63_offline.py` | understands `EXECUTED_RECONCILED` and reconciled skips |

## Execution path with E64 controls

```
mission contract ──▶ kernel (state machine, approvals, cancellation)
                          │
                          ▼
                 MissionAuthority (deterministic)
                          │  ALLOW only
                          ▼
             runtime ──▶ begin_intent (idempotency key)
                          │
                          ▼
             BubblewrapSandbox ──▶ worker (no net, ro repo, rlimits, timeout)
                          │
                          ▼
             effect observer (SHA-256 before/after) ──▶ EXECUTED
                          │
                          ▼
             checkpoint ──▶ Ed25519 receipt ──▶ anchor file (separate dir)
                          │
                          ▼
             bundle ──▶ offline verifier
```

On restart, `reconcile` runs before any step. An intent with a present artifact becomes
`EXECUTED_RECONCILED` and is not re-run; an intent without one becomes `RECONCILED_NOT_EXECUTED`; an unreadable
artifact becomes `RECONCILIATION_UNKNOWN` and the mission goes to `RECOVERY_PENDING`.

## What is still outside the boundary

- Model providers (proposal only, mock in tests).
- Off-host anchoring (blocked).
- Per-child operation authorization (delegation envelope only).
- Concurrency and multi-process journal writes.
- Physical actuation.

Those are named in `LIMITATIONS_AND_UNVERIFIED_CLAIMS.md` and are the E65 agenda.
