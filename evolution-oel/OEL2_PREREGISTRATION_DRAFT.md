# OEL-2 — can the organism *invent* the macro it needs? (draft, not frozen)

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL.** This is a preregistration draft. Nothing here is
run, sealed or claimed.

## Why this is the next question

OEL-1 and OEL-1R show that a lineage can **acquire** a declared composed macro and that **verified
exchange** completes a capability it cannot invent alone. The macro itself (`parity stage + table`)
was written by the operator. That is the remaining ceiling: the organism selects and verifies
compositions, it does not invent them.

OEL-2 asks the harder question the directive names:

> Can a lineage **search over compositions of its acquired primitives**, admit a composition only
> when a different process reproduces it on a held-out split, and beat the **declared** macro at
> equal compute — or does the declared macro remain the ceiling?

Both answers are publishable. A negative says the operator's composition is the binding constraint;
a positive is the first invented research macro in this line.

## Design (proposed, not frozen)

- **Primitives:** the acquired set from OEL-1 (`PAR4`, `TT4`, `PAR3`, `TT5`, plus base `P3`).
- **Composition grammar:** depth ≤ 3 over `(parity_k, table_k, majority_k)`; enumerate the grammar,
  do **not** hand-list the macro.
- **Admission:** a composition enters the memory only if
  (a) it beats the incumbent on meta-dev by ≥ 0.05,
  (b) a **separate verify split** reproduces the gain, and
  (c) a **second OS process** re-executes it and returns an identical per-world verdict vector.
- **Arms (same compute):**
  - `DECLARED`: the OEL-1 macro, given for free.
  - `SEARCH`: enumerate the composition grammar at the same fit budget, admit the best verified.
  - `SEARCH_RANDOM`: same budget, random compositions (compute control).
  - `SEARCH_ABLATED`: no second-process reproduction (handles trust).
  - `ORACLE`: knows the true composition (upper bound).
- **Endpoint:** sealed accuracy on a **held-out family that neither the declared nor the searched
  macro was developed on**; fresh salt per generation; never used by a decision.
- **RSD-1 gate:** SESOI 0.10; paired unit = one sealed world; planned n = 24 per contrast; report
  MDE80 and required n; four outcomes (`CONFIRMED / INFORMATIVE_NULL / UNDERPOWERED / NEGATIVE`).
- **Falsifier:** if `SEARCH` ≤ `DECLARED` + 0.05 on both salts, publish that the declared composition
  is the ceiling. If `SEARCH` beats `DECLARED` but only on the development family, publish negative
  transfer.

## What would make this a real advance

1. The invented macro is **not** in the OEL-1 declared pool (membership audit).
2. It beats the declared macro on a **held-out family**, not only on the development family.
3. It survives a **fresh salt** and a **second-process** re-execution.
4. It is activated through **MCPGate** with a single-use JIT on a real workload.

## Honest limits to carry

- Constructed boolean families; the composition grammar is operator-declared (only the composition
  instance is searched).
- Two salts, one host; no external reviewer.
- A searched composition can overfit the dev split; the separate verify split and the second process
  are the only defences, and both are same-team.
- The declared macro remains the fallback if the search fails; a failure is a result, not a reason to
  relabel.

## Sequence

1. Finish OEL-1R (fresh-salt replication) and publish.
2. Freeze OEL-2 with fresh salts and the composition grammar hash.
3. Run the deterministic arms (`DECLARED`, `SEARCH`, `SEARCH_RANDOM`, `SEARCH_ABLATED`, `ORACLE`).
4. Verify from a clean copy, seal, publish, update a square.
5. Only then consider the independent reviewer and the real MCPGate activation.
