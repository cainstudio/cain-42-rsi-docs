# Recovery Model

Implementation: `worker.py`, `intent.py`, `recovery.py`, `daemon.py`, `longrun.py`.
Tests: E64 reconcile, E65 long-run faults, E66 supervisor.

## Failure → response

| Failure | Detection | Response |
|---|---|---|
| Worker crash | lease not renewed | reclaim after expiry; another worker finishes |
| Process/database restart | queue reopen | `adopt` orphan; resume checkpoint |
| Duplicate delivery | dedupe key | ignore duplicate; no second effect |
| Invalid output | handler/validation error | bounded retry; dead-letter |
| Provider outage | adapter errors/health | fallback provider; no mock silently |
| Network loss | fault / connection error | re-lease and continue |
| Clock drift | lease re-check | expired lease suspends |
| Authority revoked | decision | SUSPENDED; no further step |
| Budget exhausted | BudgetDenied | PAUSED |
| Unknown effect | intent without artifact | RECOVERY_PENDING; never success |
| Corrupt checkpoint | digest | refuse resume |
| Conflicting workers | lease owner check | foreign completion refused |

## Operation reconciliation

`EXECUTION_INTENT` before the effect; on resume: artifact present → `EXECUTED_RECONCILED` (not re-run);
absent → may retry; unreadable → `RECONCILIATION_UNKNOWN` → RECOVERY_PENDING.

Remote effects with no local artifact cannot be reconciled; they are `not_assumed` and escalate.

## Supervisor

`MissionSupervisor.scan` finds expired leases, inactive mission leases, budget thresholds, provider degradation,
memory-integrity failure and overdue milestones. `act` requires `enabled=True` and an external authorizer with
a non-agent identity; callbacks are explicit. It cannot deploy, spend or change policy.

## Limits

No process kill/host reboot orchestration, no distributed fencing, no compensation of external effects, no
escalation notifier. Those are E67 items.
