# Mission Control Kernel

Implementation: `cain/aos/kernel.py`, `cain/aos/model.py`. Tests: `tests/test_e63_aos.py`
(`test_state_machine_*`, `test_kernel_completion_requires_verified_criteria`, `test_cancel_blocks_execution_and_is_terminal`,
`test_checkpoint_resume_and_tamper_refusal`).

## Mission contract

Every mission carries: mission id, requesting principal, accountable organization, primary agent identity,
objective, success criteria, constraints, risk, capability families/allowlist, resource budget, time budget,
delegation policy, approval requirements, memory policy, execution policy, recovery policy, verification plan,
version and creation time. `MissionContract.validate()` refuses a contract without a principal, organization,
agent, objective or at least one success criterion, and refuses an unknown risk class.

## The state machine

```
CREATED → UNDERSTANDING → PLANNING → PLAN_REVIEW → CAPABILITY_SELECTION
        → CAPABILITY_ACTIVATION → READY → RUNNING
RUNNING ⇄ WAITING_FOR_DEPENDENCY | WAITING_FOR_APPROVAL | PAUSED | RECOVERING | REPLANNING | VERIFYING
VERIFYING → COMPLETED | PARTIALLY_COMPLETED | RUNNING | REPLANNING | FAILED | CANCELLED | QUARANTINED
terminal: COMPLETED, CANCELLED, EXPIRED, QUARANTINED
FAILED → REPLANNING | CANCELLED
QUARANTINED → REPLANNING | CANCELLED
```

`TRANSITIONS` is a literal mapping in `model.py`. `can_transition` reads it. The kernel refuses any edge not
in it with `MissionDenied("ILLEGAL_TRANSITION")`.

There is **no `DENIED` state**. The requested state list in the specification includes a refusal concept;
a refusal is recorded as a journal event and a step outcome, never as a mission state that could later be
treated as running. This is deliberate and tested (`test_state_machine_has_no_denied_state_and_refuses_skips`).

## Completion

`transition(..., COMPLETED)` calls `_require_completion_proof` first. Every declared success criterion must have:

- a `verify_criterion` record,
- `passed: true`,
- non-empty `evidence`.

An agent saying "done" cannot satisfy this: there is no API for that. The lab attack A05 exercises the
refusal (`COMPLETION_UNVERIFIED`), A06 the empty-evidence refusal (`EVIDENCE_REQUIRED`), A07 an unknown
criterion (`UNKNOWN_CRITERION`).

## Cancellation

`cancel()` sets a cancel epoch and transitions to `CANCELLED`. `assert_executable` refuses afterwards. The
runtime calls `assert_executable` before every step, so a cancellation between steps stops the run. A step
already inside the engine call completes; this is stated, not hidden. There is no thread-kill.

## Checkpoints and resume

`checkpoint()` writes mission state, verified criteria, approvals, evidence refs, errors, metadata and the
budget snapshot, with a SHA-256 digest. `resume()` verifies the digest and refuses a mismatch. Lab A10
demonstrates the refusal.

Resume reconstructs the mission in memory and re-attaches the journal. It does not replay engine calls.
The runtime separately refuses to re-execute a step that already has an `EXECUTED` event
(`test_runtime_does_not_duplicate_an_executed_step`).

## Approvals

`request_approval` records the gate and, when running, moves to `WAITING_FOR_APPROVAL`. `approve` requires a
named human: empty, `agent`, `self` and `system` are refused. `assert_executable` refuses whenever any
approval is pending, in any state (invariant I18).

## Mission history

`history()` returns the journal events for the mission. The journal is append-only with SQLite triggers
refusing `UPDATE` and `DELETE`, and per-event `prev_hash`/`digest`. See `MISSION_CONTINUITY_AND_JOURNAL.md`
for the exact threat model.

## Honest limits

- Single process, single writer.
- No distributed state machine, no consensus, no fencing token.
- `EXPIRED` is available via `expire()` but is not enforced by a background clock; the caller/runtime must call it.
  The supervisor's `max_wall_time_s` is the runtime-side check.
- Resume trusts the local checkpoint file. The digest catches accidental or post-hoc edits, not a writer who
  recomputes the digest and rewrites the pin.
