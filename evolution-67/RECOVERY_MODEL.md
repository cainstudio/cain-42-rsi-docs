# Recovery Model

Implementation: `worker.py`, `intent.py`, `fleet.py`, `recovery.py`, `daemon.py`.

| Failure | Detection | Response |
|---|---|---|
| Worker crash | process exit / heartbeat gap | replacement worker, task reassigned |
| Worker hang | no result within timeout | task reported failed; kill and replace |
| Parent restart | journal/checkpoint | resume; reconcile intents |
| DB restart | SQLite reopen | `adopt` orphaned task |
| Duplicate delivery | dedupe key / op digest | ignored / REPLAY |
| Provider outage | adapter errors | fallback; no silent mock |
| Authority revocation | decision | task denied; mission suspended |
| Budget exhaustion | BudgetDenied | mission paused |
| Unknown effect | intent without artifact | RECOVERY_PENDING |
| Stale checkpoint | digest/contract identity | refuse resume |

## Reassignment

`fleet.submit` marks a task failed if the worker dies. A caller can spawn a replacement and resubmit with the same
task id. The parent records both attempts. The worker operation digest prevents a replayed operation on the same
grant.

## Not automatic

The parent does not auto-reassign in a background loop; a caller/supervisor must do it. The supervisor proposes;
it does not execute without an external authorizer.

## Not solved

Remote non-idempotent effects, host reboot orchestration, worker state migration, task-level exactly-once.
