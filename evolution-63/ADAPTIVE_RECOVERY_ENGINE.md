# Adaptive Recovery Engine

Implementation: `cain/aos/recovery.py`. Tests: `test_recovery_never_retries_denial_or_partial_effect`,
lab A28/A29, invariant I13.

## Classification

`FailureKind`: MODEL, TOOL, NETWORK, AUTHENTICATION, AUTHORIZATION, RESOURCE_EXHAUSTION, INVALID_OUTPUT,
SCHEMA, DEPENDENCY, MEMORY, STALE_STATE, CONFLICTING_OBSERVATIONS, SUBAGENT, TIMEOUT, PARTIAL_EFFECT,
VERIFICATION.

Each maps to a recovery action: RETRY, ALTERNATIVE_CAPABILITY, REPLAN, CHECKPOINT_ROLLBACK, QUARANTINE,
ESCALATE, STOP.

## Hard rules in code

| Failure | Decision | Why |
|---|---|---|
| AUTHORIZATION | `REPLAN`, not allowed | a denial is a decision, not a transient error |
| AUTHENTICATION | `REPLAN`, not allowed | retrying with the same credential cannot help |
| RESOURCE_EXHAUSTION | `ESCALATE`, requires approval | only an authorized expansion changes the limit |
| PARTIAL_EFFECT | `ESCALATE`, requires approval | never auto-retry an external effect that may have happened |
| VERIFICATION | `REPLAN`, not allowed | the test is not the thing to change |
| non-idempotent + no policy | `ESCALATE` | a retry could duplicate the effect |
| retries exhausted | alternative or `ESCALATE` | bounded |

`RecoveryEngine(retry_denials=True)` raises `ValueError` at construction. There is no configuration that turns
a denial into a retry.

## Bounded retry with backoff

Delay is `min(max_backoff, base * 2^(attempts-1))`. Attempts are counted and compared to `max_retries`.
The runtime records a `RECOVERY_RETRY` event and does not re-execute a step that already has an `EXECUTED`
event, so a resume cannot duplicate a completed effect.

## What is not implemented

- No automatic compensation/rollback of an external system. The doc says "escalate" because a rollback cannot
  be claimed for a service that does not support one.
- No model fallback: there is no model in the execution path.
- No checkpoint rollback execution beyond resuming the last checkpoint; the runtime does not rewind engine
  side effects.
- Failure classification is a string heuristic (`classify`), used by callers; the runtime currently treats an
  engine exception as a failure and lets the supervisor decide.

## Honesty statement

A policy denial must remain denied unless authority or policy legitimately changes. The code enforces this by
refusing to construct a retrying engine for denials and by making `authorize_operation` deterministic on the
contract; there is no "denied → retry with different parameters" path in the runtime (parameters are bound to
the decision digest).
