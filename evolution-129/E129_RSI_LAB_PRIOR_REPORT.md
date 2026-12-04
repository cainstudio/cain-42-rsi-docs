# E129 final report — governed recursive self-improvement, measured

**Entity:** FIRME AI CORPORATION
**Date:** 2026-11-21
**Branch state:** `be3494d96` plus the E129 working tree
**AGI status:** NOT ACHIEVED

## Verdict

**POSITIVE_BOUNDED.** A system that writes its own executable policy library extended its sealed
capability across generations, beat frozen, random, flat and compute controls on total sealed tasks
and on the tier that requires compounding, and did so under a governance boundary it could not edit.

This is one measured loop in a constructed integer-rule domain. It is **not** AGI, **not** VAGI,
and **not** unrestricted recursive self-improvement.

## Headline

| quantity | value |
|---|---:|
| generations per arm | 4 |
| arms | main, frozen, random, flat, compute |
| sealed tasks per generation | 48 |
| scored task evaluations | 960 |
| actual elapsed | 540.5 s |
| main sealed tasks fully solved | 8 → 28 → **35** → 35 |
| library entries | 21 → 35 → 67 → **96** |
| library max primitive depth | 1 → 2 → 4 → **8** |
| self-written macros at final generation | **75** |
| emergent sealed tasks (unsolved at gen 0) | **27**, tiers 2, 3, 4, 6, 8 |
| gates | **11 / 11** |
| independent offline checks | **1,933 / 1,933** |
| AGI status | **NOT ACHIEVED** |

## The compounding curve (main arm)

Each cell is the fraction of query predictions correct. Tiers are nominal concept counts.

| generation | library | depth | T1 | T2 | T3 | T4 | T6 | T8 |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 0 | 21 | 1 | 1.000 | 0.000 | 0.000 | 0.000 | 0.000 | 0.000 |
| 1 | 35 | 2 | 1.000 | **1.000** | **1.000** | 0.375 | 0.000 | 0.125 |
| 2 | 67 | 4 | 1.000 | 1.000 | 1.000 | **1.000** | 0.125 | 0.250 |
| 3 | 96 | 8 | 1.000 | 1.000 | 1.000 | 1.000 | 0.125 | 0.250 |

The step that matters: **tier 4 goes from 0.000 at generation 0 to 0.375 at generation 1 to 1.000
at generation 2**, when the library first contains depth-4 macros assembled from generation 1's
depth-2 macros. The search depth never changed.

## Controls (same 4 generations, same sealed set)

| arm | sealed tasks fully solved | library | max depth | T4 accuracy |
|---|---:|---:|---:|---:|
| **main** | **35 / 48** | 96 | **8** | **1.000** |
| flat (directed, no macro-of-macro) | 28 / 48 | 36 | 2 | 0.375 |
| compute (frozen library, 4 steps / 400k) | 20 / 48 | 21 | 1 | 0.000 |
| random (same entry count, undirected) | 16 / 48 | 53 | 2 | 0.000 |
| frozen (no writes) | 8 / 48 | 21 | 1 | 0.000 |

The compute arm has **more** search than the main arm and solves fewer tasks, so the gain is not
compute. The random arm adds **more** entries than the main arm at generation 1 and solves fewer,
so it is not "any vocabulary growth". The flat arm has the same directedness but cannot build a
macro from a macro; it stalls at depth 2 and at T4 = 0.375.

Disclosed tie: the flat arm reaches nominal tier 8 on **one** task whose concept chain collapses
to a shorter program. Raw "highest tier reached" is therefore not a clean discriminator; the
per-tier comparison and total solved count are. Both are reported.

## What the system actually writes

- Generation 0: 14 macros admitted from 11 solved development tasks.
- Generation 1: 32 macros admitted from 37 solved development tasks; library depth 2 → 4.
- Generation 2: 29 macros admitted from 40 solved development tasks; library depth 4 → 8.
- Generation 3: 0 admitted; the 96-entry library bound was reached and recorded.

Every macro records its body, its full primitive expansion and its support. Every expansion is
re-checked by the verifier on probe inputs and by re-applying the program to the sealed queries.

## Governance evidence

- 2 live proposals naming the verifier and the task generator were **refused**.
- 0 generations rolled back for development regression.
- 4 valid SHA-256 journal chains (one per arm); the main chain head is
  `26c9f0058e0ff00f…`.
- The sealed answer key is committed at
  `f48cbd947192d06e3dcc360798848e77fc638b4ae77e5de22593c54e2f1dd8f8`.
- Bundle Merkle root `07fdca497a5cc021802919dbec73fee81f422ea3cfc17aa4ee23de49e5782c3f`,
  47 files, Ed25519 fingerprint `b01d18ce0fb4aa13`.
- The verifier imports no CAIN code and re-applies every recorded program.

## Saturation (important)

The loop **saturated at generation 2** on sealed tasks. Generation 3 raised the maximum library
depth from 4 to 8 but added **zero** sealed solves, because:

1. the library reached its declared 96-entry bound and admitted nothing at generation 3; and
2. the development curriculum does not exercise every higher-order combination, so the needed
   depth-8 macros were not all available.

This is a bounded resource/coverage result. It is evidence for a compounding loop, not evidence for
unbounded or exponential RSI. A larger library bound, a broader development curriculum and more
generations are the obvious next experiment.

## Continuous-mode check (not an all-day soak)

`longrun` runs complete, self-verifying campaigns back to back with fresh seeds, a kill switch and
per-epoch bundles. A **2-epoch × 5-arm × 2-generation** check was run (~4m46s total). Both epochs
verified, both correctly returned `NEGATIVE_OR_PARTIAL` because the tier-4 gate needs generation 2
— the gate is not a rubber stamp. No multi-hour or all-day run was completed in this session; the
measured evidence is the 540.5 s campaign above.

## What would make this stronger

1. A larger dev curriculum that covers higher-order combinations, and a library bound above 96.
2. A pre-registered replication on a fresh world seed (the protocol supports it; not run here).
3. An external reviewer running `verify_e129_offline.py` on a clean checkout (BLOCKED — no named
   outside reviewer).
4. A domain with real work (repository repair, policy synthesis) instead of constructed integer
   chains. That is a separate evolution, not a relabel of this one.

## Reproduce

```bash
python3 -m cain.cain2027.e129.cli campaign --seed 128 --generations 4
python3 artifacts/e129/verify_e129_offline.py artifacts/e129
python3 -m pytest tests/test_e129_rsi.py -q
```

The campaign refuses to sign a bundle unless its pre-sign verifier passes, then verifies the signed
bundle again. A failure stops the run; nothing is issued.
