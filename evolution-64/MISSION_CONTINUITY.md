# Mission Continuity — intent, reconciliation, checkpoints, backup

Implementation: `cain/aos/intent.py`, `cain/aos/kernel.py`, `cain/aos/backup.py`.
Tests: `tests/test_e64_aos.py` (`test_reconcile_*`, `test_runtime_does_not_rerun_*`, `test_backup_*`).

## The gap E64 closed

E63 sequence:

```
EXECUTION_ATTEMPTED  →  engine writes artifact  →  EXECUTED
                         ^ crash here leaves no record
```

E64 sequence:

```
EXECUTION_INTENT(idempotency_key)  →  engine writes artifact  →  EXECUTED(evidence)
```

On restart, `reconcile` inspects the workspace for the artifact named `<mission>.<step>.json`:

| Observation | Event | Runtime behaviour |
|---|---|---|
| artifact present, valid JSON | `EXECUTED_RECONCILED` | step counts as executed, **not re-run** |
| artifact absent | `RECONCILED_NOT_EXECUTED` | step may run again under a fresh decision |
| artifact unreadable | `RECONCILIATION_UNKNOWN` | mission → `RECOVERY_PENDING`; runtime raises |

The idempotency key is `sha256(mission|step|sku|operation_digest)`, recorded with the intent.

## What this is and is not

It is reconciliation against a **local observable artifact**. It is not a distributed transaction. If a
capability's effect is remote and leaves no local artifact, this mechanism cannot tell whether the effect
happened. Such capabilities must declare `idempotency: not_assumed` and are never auto-retried by the recovery
engine; they escalate.

## Checkpoints

`kernel.checkpoint` stores mission state, contract, verified criteria, approvals, evidence refs, errors,
metadata and budget, with a digest and (optionally) encrypted payload. `resume` verifies the digest and refuses
a contract-identity change.

## Cross-session and cross-process restart

Tested: a checkpoint is written, a new kernel instance resumes it, the mission state and criteria are restored,
and reconciled steps are skipped. Not tested: two processes running the same mission concurrently. Do not assume
that works.

## Backup and restore

`create_backup` checkpoints SQLite WAL, then writes a `tar.gz` with `manifest.json` containing SHA-256 for each
file. It does **not** include the keyring.

`verify_backup` refuses path traversal, undeclared files and digest mismatches. `restore_backup` verifies first,
then extracts, then re-verifies the journal chain and every tenant's memory chain with the caller's keyring.
A restore with the wrong keyring fails closed and leaves no usable restore.

Measured: backup created, verified and restored with journal and memory chains intact
(`artifacts/e64/backup_restore.json`). A tampered archive is refused before extraction
(`test_tampered_backup_is_refused_before_restore`).

## Limits

- Backup is local; off-host copy depends on replication (see final report).
- No incremental backup.
- No scheduler for periodic checkpoints; the runtime checkpoints after each executed step and the caller may
  checkpoint explicitly.
- Encryption at rest requires the keyring; losing it loses the data.
