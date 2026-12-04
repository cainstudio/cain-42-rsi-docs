# Formal Invariants — E67

Implementation: `check67.py` (E66 I1–I26 + E67 I27–I32).
Result: **32/32 held**; Z3 `unsat` for I2, I5, I17, I22 (from E66).

| ID | Property | Check |
|---|---|---|
| I1–I26 | E66 invariants | see `docs/evolution-66/FORMAL_INVARIANTS.md` |
| I27 | Worker is a distinct OS process | pid ≠ parent pid |
| I28 | Task requires child capability and side effect | authorize matrix |
| I29 | bwrap worker cannot read host or network | live probe |
| I30 | Fleet is hard-bounded | spawn beyond max_workers |
| I31 | Provider record has class and request id | record fields |
| I32 | Deliverable hash is verifiable | sha256 recompute |

## Z3 (inherited)

- I2 acyclic ordering
- I5 child attenuation
- I17 high-risk requires verification
- I22 supervisor default

## Assumptions

- Parent authority key is uncompromised.
- Fleet count is enforced in `spawn`; a second parent could create its own fleet (no global quota).
- I29 depends on bwrap being installed and user namespaces enabled.
- I32 proves bytes, not correctness.

No TLA+/Alloy model or distributed refinement proof exists.
