# Mission Continuity and Journal

Implementation: `cain/aos/journal.py`. Tests: `test_journal_chain_detects_tamper_and_refuses_delete`,
`test_journal_pinned_head_detects_truncation`, `test_checkpoint_resume_and_tamper_refusal`.

## Storage

One SQLite file per mission store (WAL mode). Tables:

- `events(seq PRIMARY KEY, event_id UNIQUE, mission_id, kind, actor, occurred_at, prev_hash, body, digest)`
- `checkpoints(mission_id PRIMARY KEY, seq, state, payload, digest, saved_at)`
- SQLite triggers `events_no_update`, `events_no_delete` refuse modification through any connection to the file.

## Event shape

Each event binds: mission id, event id, actor, timestamp, sequence, previous event hash, event type, body
(artifact references, decision, result), and a SHA-256 digest over its own canonical body plus `prev_hash`.
The first event's `prev_hash` is 64 zeros.

Event kinds used by the runtime: `MISSION_CREATED`, `MISSION_TRANSITION`, `PLAN_CREATED`, `DECISION`,
`EXECUTION_ATTEMPTED`, `EXECUTED`, `EXECUTION_FAILED`, `STEP_SKIPPED`, `BUDGET_DENIED`,
`CHECKPOINT_SAVED`, `CRITERION_VERIFIED`, `APPROVAL_REQUESTED`, `APPROVAL_GRANTED`, `MISSION_RESUMED`,
`RECOVERY_RETRY`, `DENIED`.

## What the journal guarantees — and what it does not

**Guarantees relative to a pinned head:**

- modifying an event changes its digest → verification fails;
- deleting an event breaks `seq` and `prev_hash` → verification fails;
- reordering breaks `seq`/`prev_hash` → verification fails;
- truncating the tail is detected when the verifier is given the pinned head digest.

**Does not guarantee:**

- immutability. Someone with write access to the file can drop the triggers, edit events and recompute the
  chain. If they also rewrite the pinned head, local verification passes. Only an external anchor (a value the
  attacker cannot change, e.g. a co-signed receipt or an append-only remote log) detects that case.
- that the body is true. A correctly chained event saying "executed" is evidence that the runtime recorded it,
  not proof that the effect happened. The artifact digest is what ties an execution claim to bytes on disk.

The offline verifier therefore checks both the chain and the artifact digests.

## Checkpoints

A checkpoint contains mission state, contract, verified criteria, pending approvals, evidence refs, errors,
metadata, budget limits/used, and an `extra` payload (last step, results). Its digest covers state, payload and
journal seq. `load_checkpoint(verify=True)` refuses a mismatch.

## Crash recovery

The lab and benchmark inject a crash at a fraction of the mission. AOS calls `checkpoint()`, then `resume()`:

- the checkpoint digest is verified;
- the mission is rebuilt with its verified criteria and approvals;
- the journal `EXECUTED` events are used to skip already-completed steps, preventing a duplicate effect.

Measured in `artifacts/e63/benchmark.json`: AOS recovered after crash in **4/4** runs at lengths 10/50/100/250,
with verified completion **4/4** and false success **0**.

## Duplicate events, interrupted writes, corrupted checkpoints

- Duplicate delivery: `event_id` is `UNIQUE`; a duplicate id is refused by SQLite.
- Interrupted append: each append runs inside `BEGIN IMMEDIATE`; a failure rolls back and raises.
- Corrupted checkpoint: digest mismatch → `ValueError`, resume refused (lab A10).
- Partial execution: a step with an `EXECUTED` event is skipped on retry; a step without one may re-run.

## Reconstructing a mission

```python
kernel = MissionControlKernel(MissionJournal(path))
mission = kernel.resume(mission_id)
events = kernel.history(mission_id)
```

The mission's current state, criteria and approvals come from the checkpoint; the full causal history comes
from the journal. Neither is reconstructed from a free-text summary.
