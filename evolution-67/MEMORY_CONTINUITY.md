# Memory and Continuity

Implementation: `memory.py`, `journal.py`, `intent.py`, `worker.py`, `fleet.py`.

## Across workers and restarts

- Parent journal and memory are durable; workers have no DB access.
- Worker artifacts are written to a workspace; the parent hashes and records them.
- Worker death is detected by process exit; the parent can spawn a replacement and reassign.
- Task results are tied to a signed grant and an operation digest; a replay is refused.
- The mission journal/checkpoint/intent mechanisms from E64/E65 remain the continuity backbone.

## Epistemic classes

Memory records carry OBSERVED, VERIFIED, DERIVED, ASSERTED, CONTRADICTED. Worker output is OBSERVED until an
independent verifier checks it; it is never auto-upgraded by repetition.

## Tenant and permission control

Memory queries filter by tenant; child grants do not include a memory path or credential. In the current worker
protocol, a worker cannot read mission memory at all. Future memory-sharing must be an authorized API, not a
shared database.

## Limits

- Worker context is not persisted between tasks (the grant is; the process holds no task memory).
- No cross-worker knowledge sharing yet.
- No retention scheduler.
- Remote effects cannot be reconciled.
