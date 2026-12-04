# E131 deep dive — the ceiling is the search frontier, not the vocabulary

**Date:** 2026-11-21
**Predecessors:** E129 (working bounded RSI), E130 (open-ended scaling, 8 generations)
**AGI status:** NOT ACHIEVED.

## 1. What E130 measured

E130 scaled the three levers that bounded E129:

- development pool 41 → 347 tasks, with a fresh 72-task slice every generation;
- library cap 96 → 512, with the engine searching the top 64;
- the improver chooses one of four compression strategies per generation;
- eight generations instead of four.

The completed main curve:

| generation | library | depth | sealed solved |
|---:|---:|---:|---:|
| 0 | 21 | 1 | 6 |
| 1 | 69 | 3 | 25 |
| 2 | 69 | 3 | 25 |
| 3 | 117 | 6 | 25 |
| 4 | 165 | 12 | 25 |
| 5 | 208 | 13 | 26 |
| 6 | 246 | 13 | 26 |
| 7 | 273 | 14 | 26 |

The library grew thirteenfold and the maximum macro depth reached 14. Sealed solves moved from 6
to 26 and then **stopped**. Tier 6 never exceeded 2/6; tiers 8, 12 and 16 stayed at zero.

That is not a vocabulary failure: the system had plenty of macros. It is a **reachability** failure:
the sealed tasks needed compositions the engine's fixed search frontier could not assemble from
the macros it held.

## 2. The fixed frontier is the hidden constraint

Every E129/E130 evaluation searched **the top 64 entries, three deep**. That is a choice, and it
is wrong for some tasks:

- A tier-6 task is six concepts (12 primitive applications).
- With depth-2 concept macros and a 3-entry limit, the engine reaches at most 6 primitive
  applications — half the task.
- To reach 12, it needs either the exact depth-4 chunks (coverage-limited) or **six concept
  macros in sequence**.
- Six concept macros require a depth-6 search over the concept layer. That is 8⁶ = 262,144
  candidates — entirely affordable inside one task's evaluation budget.

The engine never tried it because its frontier was fixed at 64 × 3. The library had the alphabet;
the search policy refused to spell the word.

## 3. The intervention: a per-task escalating portfolio

E131 keeps the library and the improver, and changes only the search policy:

```
try the baseline frontier      (64 entries, 3 deep, 90k evaluations)
if unsolved, try a mid layer   (16 entries depth <= 4, 4 deep, 70k)
if unsolved, try the alphabet  (8 concept macros, 6 deep, 280k)
stop at 440k total
```

The three frontiers share one budget. The baseline runs first, so easy tasks keep their cheap
solve. Hard tasks escalate. The concept-layer plan searches **exactly depth-2 entries** (not
primitives, not deeper macros), so it is genuinely spelling with the learned alphabet.

A unit check: a sealed tier-6 task that the fixed frontier cannot solve is solved by the portfolio
in **168,822 evaluations**, using the concept layer at depth 6.

## 4. Why this is still self-improvement

The portfolio does not add hand-written concepts. The alphabet it spells with is the set of
depth-2 macros the system wrote from its own solved development programs. The portfolio is a
*search policy* over that self-written alphabet; the improver still writes the alphabet.

The claim under test is therefore narrow and falsifiable:

- **portfolio arm** (pairs + portfolio) beats **fixed arm** (pairs + fixed frontier);
- **portfolio arm** beats **compute-matched arm** (fixed frontier with the same 440k budget);
- **main arm** (meta strategy + portfolio) is at least as good as the portfolio arm.

If the portfolio only wins because it spends more compute, the compute-matched arm will match it.
If it wins because it can reach deeper compositions, the compute arm cannot.

## 5. What this does and does not establish

It establishes that, in this substrate, the binding constraint after vocabulary scaling is the
**search frontier**, and that a fixed evaluation budget can be spent on depth instead of breadth.

It does not establish general intelligence, unbounded RSI, or that the same intervention transfers
to real code. It is a controlled, constructed-domain result about where the next unit of capability
comes from.
