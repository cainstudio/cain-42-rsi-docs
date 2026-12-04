# E95 — continual / backward revision

## Mechanism

Each macro is a validated action with provenance and confidence 0.5. Reuse outcomes update confidence
asymmetrically: at most +0.05 for success, at most -0.50 for failure. Two failures below 0.25
quarantine the record. History is append-only; every view carries `grants_authority: false`.

## Measured

- Macros before revision: **9**; trusted after revision: **9**.
- Removed: none.
- Held-out composition before: **79/90**;
  after: **79/90**.
- Decision: **E95-H5-revised**.
- Memory chain valid: **True**.

## Limit

This is outcome-based revision, not causal identification. A macro's confidence changes because a
family it was used in failed; the engine does not isolate the macro's causal contribution. That is
why the causal-memory gate is PARTIAL, not PASS.
