# E130 deep dive — from a working RSI loop to its measured ceiling

**Date:** 2026-11-21
**Predecessor:** E129 (`artifacts/e129/`, 11/11 gates, 1,933 checks)
**AGI status:** NOT ACHIEVED.

## 1. What E129 proved, and where it stopped

E129 demonstrated a real, bounded compounding loop:

- generation 0 → 2 raised sealed tier-4 accuracy from 0.000 to 1.000;
- the library grew 21 → 96 entries and max primitive depth 1 → 8;
- frozen, random, flat and compute controls were all beaten.

Then it saturated. Generation 3 added depth 8 but **zero** sealed solves. The artifact itself
recorded why:

1. the library hit a hard **96-entry bound** and admitted nothing at generation 3;
2. the development curriculum was **thin** at higher orders — 8 tier-6 and 0 tier-8 tasks — so the
   higher-order macros the sealed set needed were never learned;
3. only the **library** was self-modified. The improvement operator (compress adjacent pairs) was
   fixed by the authors.

That is the honest ceiling of E129: a proof of principle, not a scalable RSI.

## 2. What "maximum potential" means for this substrate

It does **not** mean claiming unbounded intelligence. It means finding the ceiling of the
mechanism under controlled scaling, and identifying the next binding constraint when the ceiling
is reached. Three levers are available without changing the claim:

| lever | E129 | E130 |
|---|---|---|
| **curriculum** | 41 fixed development tasks | 347-task pool; a fresh balanced 72-task slice each generation |
| **library** | 96-entry hard cap | 512-entry cap; search sees the top 64 by learned prior |
| **improver** | one fixed compression rule | four strategies; the system selects one per generation on a held-out development probe |
| **generations** | 4 | 8 |
| **sealed reach** | tiers 1–8 | tiers 1–16 |
| **replication** | one seed | a second seed (separate run) |

These are the axes on which a library-learning RSI can actually scale. Each is measured; none is
assumed to help.

## 3. Why a rotating curriculum is the right response to saturation

E129's development set was fixed. Once the engine had learned every fragment in it, more
generations could only add macros that no development task exercised. A fixed curriculum is a
closed set; a compounding loop needs an open stream.

E130 keeps a large pool and presents a different balanced slice each generation: 8 tier-1, 16
tier-2, 20 tier-3, 16 tier-4, 8 tier-6 and 4 tier-8 tasks. Over eight generations the loop sees
far more combinations than any single slice, while the sealed set stays frozen. The engine cannot
memorise the slice because it changes.

This is still a constructed curriculum, but the *open-endedness* is real: the system is not told
which combinations will appear next.

## 4. Why the improver must improve

A fixed compression heuristic is a hidden human prior. E129's operator always took adjacent pairs.
That works at depth 2 and stalls when triples or deeper fragments are the useful unit.

E130 gives the improver four strategies:

- `pairs` — adjacent two-entry fragments (E129);
- `subchains` — adjacent pairs and triples;
- `support2` — recurring fragments first, then rarer triples;
- `deep` — deepest fragments first.

Each generation, before touching the real library, the system builds a candidate library under
every strategy, evaluates it on a **held-out development probe**, and promotes the strategy with
the most probe solves per unit of search. The improvement operator is selected by the system's own
measured experience.

That is the new claim to test: *the meta arm beats the fixed-strategy arm*. If it does not, the
meta claim is reported negative even if the object-level loop still compounds.

## 5. Why the library can grow without making search intractable

A 512-entry library cannot be enumerated at depth 3 (134 million chains). E130 therefore separates
**storage** from **search**: the library may hold 512 entries, but the engine searches only the top
64 by a learned prior (support, depth and past use). This is a policy choice, disclosed. It means
a macro can exist and be dormant; the prior is part of what the system learns.

The risk is that a useful macro falls outside the top 64. The campaign records budget exhaustion
and per-tier coverage, so that failure mode is visible rather than hidden.

## 6. The hard question the run must answer

E129's gain was real but small in absolute terms (35/48 sealed tasks). E130 must show one of:

1. **more reach**: sealed tiers 12 or 16 become solvable, not just tiers 2–4;
2. **more solved**: the final arm beats E129's 35/48 on a comparable set;
3. **a better improver**: the meta arm beats the fixed-strategy arm at equal generation count;
4. **a clean negative**: scaling the three levers does not move the ceiling, and the binding
   constraint is identified.

Any of these is a result. Only (1)–(3) support a stronger RSI claim; (4) is published as the
ceiling of this substrate.
