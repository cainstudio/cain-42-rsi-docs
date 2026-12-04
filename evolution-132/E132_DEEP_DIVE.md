# E132 deep dive — the alphabet was the bottleneck

**Date:** 2026-11-21
**Lineage:** E129 (bounded RSI) → E130 (scale everything) → E131 (portfolio, failed) → E132
**AGI status:** NOT ACHIEVED.

## 1. E130: scaling did not move the ceiling

E130 scaled the curriculum (347 tasks, rotating slices), the library (512 cap), the improver (four
strategies) and the run length (8 generations). Main sealed solves went 6 → 25 → 26 and stopped.
The library reached 273 entries and depth 14. The ceiling was not vocabulary volume.

## 2. E131: the portfolio hypothesis, and two failures

The hypothesis was right: a per-task portfolio can search eight concept macros six deep
(8⁶ = 262k) instead of 64 mixed macros three deep. A unit check solved a tier-6 task that the
fixed frontier could not.

The campaign exposed two independent failures:

1. **Harness bug.** The `plan` arm was omitted from the improvement branch, so it never learned a
   library at all (21 primitives, 8/48). Its result is invalid and is labelled as a bug, not a
   capability result.
2. **Alphabet incompleteness.** The main arm learned a depth-2 layer of 27 macros, but the top-8
   by learned prior contained only **6 of the 8 authored concepts**. One failing sealed task needed
   `inc∘double`; its equivalent (`double∘add2`) existed but ranked outside the top-8. The deep
   frontier searched the wrong eight functions. A meet-in-the-middle over all 27 depth-2 macros was
   too large (27⁶).

Diagnosis on the saved generation-1 library:

```
top-8 depth-2 by prior: 6 true concepts + 2 non-concept pairs
missing concept function: inc∘double (present as double∘add2, ranked 9)
tier-6 tasks: 2/6 solved, 4 budget-exhausted
```

The ceiling was not the search budget. It was **which functions the search was allowed to use**.

## 3. Why the curriculum did not guarantee the alphabet

The tier-1 development tasks were random. Eight random single-concept tasks do not guarantee
coverage of eight concepts. A concept that never appears alone is learned only if it happens to be
an adjacent pair in a solved chain — and the engine often solves a task with an equivalent chain,
so the authored pair is never written.

That is a curriculum-coverage bug, not a learning limit. The fix is to guarantee one tier-1 task
per concept.

## 4. E132: three fixes

1. **Concept-complete curriculum.** Eight tier-1 development tasks, one per authored concept. The
   slice always includes them. The system still learns the concepts itself; the curriculum only
   guarantees that each is exercised alone.
2. **Alphabet pinning.** The tier-1 solved programs identify the learned single-concept alphabet.
   Those entries are pinned above every other depth-2 macro. The deep frontier now searches the
   eight functions the system actually learned as concepts, not eight high-frequency fragments.
3. **Functional deduplication.** Two syntaxes for the same function (e.g. `inc∘double` and
   `double∘add2`) cannot both occupy alphabet slots. The library keeps one representative.
   A meet-in-the-middle fallback over the depth-2 layer covers residual selection errors.

## 5. The unit result

With the alphabet pinned to the eight learned concepts, the portfolio solves **all six tier-6
sealed tasks**:

| task | status | frontier | evaluations |
|---|---|---|---:|
| t6-0000 | SOLVED | alphabet depth 6 | 328,383 |
| t6-0001 | SOLVED | alphabet depth 6 | 242,457 |
| t6-0002 | SOLVED | alphabet depth 6 | 217,257 |
| t6-0003 | SOLVED | baseline | 6,738 |
| t6-0004 | SOLVED | alphabet depth 6 | 320,747 |
| t6-0005 | SOLVED | mid layer | 102,875 |

Compare E130's main arm: **2/6** on the same tier. The difference is not more library entries or
more generations. It is the right eight functions plus a frontier that can spell six of them.

## 6. What E132 measures

The campaign runs three generations with five arms:

- `main` — meta strategy + pinned alphabet + portfolio;
- `plan` — pairs + pinned alphabet + portfolio (isolates the search change);
- `fixed` — pairs + pinned alphabet + fixed 64×3 frontier (isolates the library from the frontier);
- `compute` — frozen library + fixed frontier + a 3.44M budget (isolates compute);
- `frozen` — no library, fixed frontier.

The claim is: `plan` beats `fixed` (the frontier matters) and `compute` (compute alone does not).
`main` then asks whether strategy selection adds anything.

If tier 6 rises from 2/6 to 6/6 and total sealed solves rise from 26, the binding constraint was
the alphabet, and the next ceiling (tiers 8/12/16) is a separate experiment.

This is still a constructed domain. It is not AGI, not unbounded RSI, and not a claim that the same
fix transfers to real code.
