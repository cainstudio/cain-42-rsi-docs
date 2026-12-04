# Mission Lifecycle

Implementation: `cain/aos/model.py`, `cain/aos/kernel.py`, `cain/aos/longrun.py`.
Tests: E63/E64 state tests, E65 long-run tests.

## States

24 states: CREATED, UNDERSTANDING, PLANNING, PLAN_REVIEW, CAPABILITY_SELECTION, CAPABILITY_ACTIVATION,
READY, RUNNING, WAITING_FOR_DEPENDENCY, WAITING_FOR_APPROVAL, PAUSED, SUSPENDED, DENIED, RECOVERY_PENDING,
RECOVERING, REPLANNING, VERIFYING, VERIFICATION_FAILED, PARTIALLY_COMPLETED, COMPLETED, FAILED, CANCELLED,
EXPIRED, QUARANTINED.

E64 added DENIED/SUSPENDED/RECOVERY_PENDING/VERIFICATION_FAILED. E65 adds no state; it adds the long-run
mechanisms that use them.

## Lifecycle rules

- Transitions are a literal map; anything else is `ILLEGAL_TRANSITION`.
- COMPLETED requires a passing, evidence-bearing verification for every declared criterion.
- DENIED has no edge to RUNNING or COMPLETED.
- CANCELLED, EXPIRED and QUARANTINED have no edge to COMPLETED.
- `assert_executable` refuses cancelled/expired/quarantined/completed missions and any mission with a pending
  approval, before every step.
- Every transition appends a journal event with from/to/reason/actor; terminal outcomes therefore have records.

## Long-run lifecycle

```
READY → RUNNING → (steps, checkpoints) → VERIFYING → COMPLETED
             ├── lease expiry → SUSPENDED
             ├── authority revoked → SUSPENDED
             ├── budget exhausted → PAUSED
             ├── unknown effect → RECOVERY_PENDING → RECOVERING → RUNNING
             └── criteria fail → VERIFICATION_FAILED → REPLANNING | FAILED
```

## Resume rules

On resume the runtime revalidates, in order:

1. checkpoint digest;
2. contract digest against the checkpoint and the live mission (`CONTRACT_IDENTITY_MISMATCH`);
3. mission state (terminal → refuse);
4. pending approvals;
5. execution intents and artifacts (`reconcile`);
6. an unknown reconciliation → `RECOVERY_PENDING`, not success;
7. a new authority decision for any step that will run.

A resumed mission cannot gain permissions: the contract is unchanged, and the same authority decides.

## Cancellation

`cancel()` records an epoch, transitions to CANCELLED, and cancels queued tasks in the long-run queue. A running
engine call is not killed mid-call; the next `assert_executable` stops the loop. This is stated, not hidden.

## What is not guaranteed

- No cross-process fencing: two kernels on the same store are unsupported.
- No host-level restart orchestration; a restart requires an operator (or a supervisor) to call `resume`.
- No automatic lease renewal; a new lease needs a new approval.
