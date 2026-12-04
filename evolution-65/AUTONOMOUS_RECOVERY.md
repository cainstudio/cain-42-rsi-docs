# Autonomous Recovery

Implementation: `cain/aos/recovery.py` (E63), `intent.py` (E64), `worker.py` + `longrun.py` (E65).
Tests: E63 recovery, E64 reconcile, E65 long-run faults.

## Failure classes handled

| Failure | Detection | Recovery |
|---|---|---|
| Worker crash | lease not renewed | lease expiry → another worker reclaims |
| Process/database restart | queue reopened | `adopt` orphaned task |
| Duplicate delivery | dedupe key UNIQUE | duplicate ignored |
| Invalid engine output | exception / bad record | retry with bounded attempts, then dead-letter |
| Network loss | fault injection | re-lease and continue |
| Clock drift | virtual clock jump | lease check re-evaluated |
| Authority revocation | authority hook / fault | mission SUSPENDED, no further step |
| Budget exhaustion | `BudgetDenied` | mission PAUSED |
| Unknown effect after crash | intent without artifact | RECOVERY_PENDING; never success |
| Evidence chain broken | journal verify | bundle fails |

## Bounded retries

`RecoveryEngine`: max attempts, exponential backoff, no retry for AUTHORIZATION/AUTHENTICATION, no auto-retry
for PARTIAL_EFFECT, escalation for resource exhaustion. `retry_denials=True` raises at construction.

## Reconciliation

An `EXECUTION_INTENT` is written before the effect. On resume:

- artifact present → `EXECUTED_RECONCILED`, step not re-run;
- absent → `RECONCILED_NOT_EXECUTED`, may retry with a new decision;
- unreadable → `RECONCILIATION_UNKNOWN` → RECOVERY_PENDING.

Remote effects with no local artifact cannot be reconciled this way; they are `not_assumed` and escalate.

## Self-maintenance boundary

The system may repair queue state, reclaim leases and restore checkpoints. It must not silently modify
security policy, trust roots, keys, authority rules, approval requirements or production enforcement config.
There is no code path for those changes; they require operator action.

## Safe termination

Cancellation stops new execution at the next `assert_executable`. A running engine call is not killed
mid-call. A dead-letter task stays visible rather than disappearing.

## Measured

The 10,000-hour accelerated run injected crash, duplicate, invalid output, DB restart, clock drift and network
loss: 40/40 steps, 0 duplicate effects, recovered, completed, journal intact. This is a synthetic harness.

## Not implemented

- Real process kill/host reboot orchestration.
- Distributed lease fencing across hosts.
- Compensation/rollback of an external effect.
- Automatic escalation to a human channel (the state is set; no notifier).
