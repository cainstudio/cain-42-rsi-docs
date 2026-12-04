# Mission State Machine — E64

Implementation: `cain/aos/model.py` (`MissionState`, `TRANSITIONS`), `cain/aos/kernel.py`.
Tests: `tests/test_e63_aos.py`, `tests/test_e64_aos.py`.

## 24 states

CREATED, UNDERSTANDING, PLANNING, PLAN_REVIEW, CAPABILITY_SELECTION, CAPABILITY_ACTIVATION, READY, RUNNING,
WAITING_FOR_DEPENDENCY, WAITING_FOR_APPROVAL, PAUSED, **SUSPENDED**, **DENIED**, **RECOVERY_PENDING**,
RECOVERING, REPLANNING, VERIFYING, **VERIFICATION_FAILED**, PARTIALLY_COMPLETED, COMPLETED, FAILED, CANCELLED,
EXPIRED, QUARANTINED.

Bold states are new in E64.

## Explicit terminal and failure semantics

| State | Meaning | Exits |
|---|---|---|
| `DENIED` | Mission-level authorization refusal | REPLANNING (new authority), CANCELLED, EXPIRED, QUARANTINED. **No edge to RUNNING or COMPLETED.** |
| `SUSPENDED` | Authority/identity/lease condition blocks work | RUNNING (after reauthorization), REPLANNING, DENIED, CANCELLED, EXPIRED, QUARANTINED |
| `RECOVERY_PENDING` | An effect's outcome is unknown | RECOVERING, FAILED, CANCELLED, QUARANTINED |
| `VERIFICATION_FAILED` | Criteria not met | REPLANNING, RUNNING, FAILED, CANCELLED, QUARANTINED |
| `COMPLETED` | All criteria verified with evidence | terminal |
| `FAILED` | Irrecoverable failure | REPLANNING, CANCELLED (operator choice) |
| `CANCELLED` / `EXPIRED` / `QUARANTINED` | terminal or recovery-by-replan only | see map |

`COMPLETED` is reachable only from `VERIFYING` or `PARTIALLY_COMPLETED`. `_require_completion_proof` requires a
passing, evidence-bearing verification record for **every** declared success criterion.

## Validation

`can_transition` reads the literal `TRANSITIONS` map. The kernel raises `MissionDenied("ILLEGAL_TRANSITION")`
on any other edge and `MISSION_TERMINAL` after a terminal state (except the documented FAILED/QUARANTINED
branches). The map is data, not a convention.

## Unknown or contradictory state

- An unknown state string raises `ValueError` in `parse_state`.
- A checkpoint whose contract digest differs from the live mission raises `CONTRACT_IDENTITY_MISMATCH` on
  resume (`attach_contract`, `resume`).
- A checkpoint digest mismatch raises `ValueError`.
- A mission in a terminal state refuses execution (`assert_executable`).
- A reconciliation with an unreadable artifact moves to `RECOVERY_PENDING` and the runtime raises
  `RECONCILIATION_UNKNOWN`; it never treats unknown as success.

## Every terminal outcome has evidence

Each transition appends `MISSION_TRANSITION` with `from`, `to`, `reason` and actor. Completion additionally has
`CRITERION_VERIFIED` events. Cancellation records `cancel_epoch`; denial records `deny_epoch` and the reason.

## Adversarial transition tests

| Test | Attempt | Result |
|---|---|---|
| `test_explicit_denied_state_cannot_run_or_complete` | DENIED → RUNNING, DENIED → COMPLETED, double deny | refused |
| `test_state_machine_has_explicit_denial_and_refuses_skips` | CREATED → RUNNING; DENIED edges | refused |
| `test_cancel_blocks_execution_and_is_terminal` | run after cancel | `MISSION_NOT_EXECUTABLE` |
| `test_suspend_recover_and_verification_failed_states` | verification failure → COMPLETED | refused |
| `test_checkpoint_identity_cannot_change` | attach a different contract digest | `CONTRACT_IDENTITY_MISMATCH` |
| `test_kernel_completion_requires_verified_criteria` | complete with missing/empty evidence | `COMPLETION_UNVERIFIED` / `EVIDENCE_REQUIRED` |

## Formal check

Invariant I14 (Z3): `denied ∧ completed ∧ (denied → ¬completed)` is `unsat`. The runtime check additionally
tries the transition. See `FORMAL_INVARIANTS` results in `artifacts/e64/invariants.json`.

## Limit

The state machine is in-process. There is no distributed scheduler, fencing token or leader election. A second
process writing the same journal is not supported; SQLite serializes writers but the mission object is cached
per kernel instance and is not coordinated across processes.
