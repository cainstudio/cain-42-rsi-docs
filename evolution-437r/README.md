# E437-R — Lineage retraction and repair of poisoned experience

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL.**

## Question

When one admitted macro in a governed shared memory is found to be wrong, does deleting that
entry repair the memory — or must the memory retract the whole lineage and rebuild it from
verified parts?

## Design

- Constructed microcosm: unary functions on Z/64, six primitives, table-valued macros.
- G0: 36 verified two-op macros.
- One trusted opaque import: it claims a three-op behaviour and stores a corrupted copy.
- G1 (16) and G2 (12) are composed from stored tables, so the corruption propagates to 8
  descendants.
- Policies: `NONE`, `DELETE_ONLY`, `LINEAGE`, `REBUILD`, `QUARANTINE`.
- Sealed: 24 clean + 24 affected tasks per salt, 2 salts, 24 evaluation points per task.
- 0 model calls; one host; deterministic.

## Result

**Verdict: `LINEAGE_RETRACTION_AND_REBUILD_SUPPORTED`.**

| policy | affected solved | false usable | false records | dangling |
|---|---|---|---|---|
| NONE | 0% | 9 | 9 | 0 |
| DELETE_ONLY | 0% | 8 | 9 | 6 |
| LINEAGE | 0% | 0 | 0 | 0 |
| REBUILD | 100% | 0 | 0 | 0 |
| QUARANTINE | 0% | 0 | 9 | 0 |

- Deleting the poison is **not repair**: six descendants still point at the missing entry, the
  memory is inconsistent, and the affected tasks stay unsolved.
- Lineage retraction removes the corruption but also loses the capability built on it.
- Rebuilding from verified parts restores **100%** of affected tasks, **+100 points** over
  lineage deletion, with **0** false usable entries.
- Quarantine removes false *usability* but keeps the false *records* for audit.

## Limits

- Constructed value-table microcosm; deterministic, not LLM agents.
- One designed opaque import; an adaptive adversary that poisons a descendant after admission is
  not modelled.
- Content that no clean part can re-derive stays lost after REBUILD.
- No wall-clock or money pricing; one host; two salts.
- External reviewer **NOT OBTAINED**; no third-party audit; not general RSI, not AGI.

## Evidence

- Bundle: https://clawx.click/evidence/e437r-lineage-retraction-2026-11-27/
- Auditor: `verify_e437r_offline.py` (118/118)
- OMEGA-000000619 ALLOWED
