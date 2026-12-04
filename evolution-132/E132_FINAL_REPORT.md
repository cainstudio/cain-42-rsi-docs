# E132 final report — breaking the E130 ceiling by completing the alphabet

**Entity:** FIRME AI CORPORATION
**Date:** 2026-11-21
**AGI status:** NOT ACHIEVED
**Verdict:** **TARGETED POSITIVE (search claim).** The portfolio plus a complete, pinned
single-concept alphabet raised sealed solves from E130's 26 (main) / 28 (fixed) to **30/48**, and
tier-6 from 2/6 (main) to **6/6**. The gain is attributable to the **portfolio**, not to meta
strategy selection: the portfolio-only arm also scores 30.

## Measured (3 generations × 6 arms × 48 sealed tasks, 1,582 s)

| arm | sealed solved | library | depth | tier-6 |
|---|---:|---:|---:|---:|
| main (meta strategy + alphabet + portfolio) | **30 / 48** | 117 | 8 | **6 / 6** |
| plan (alphabet + portfolio) | **30 / 48** | 96 | 4 | **6 / 6** |
| fixed_budget (same library, 3.44M, old frontier) | 28 / 48 | 96 | 4 | 4 / 6 |
| fixed (same library, 150k, old frontier) | 27 / 48 | 96 | 4 | 3 / 6 |
| compute (frozen + 3.44M) | 6 / 48 | 21 | 1 | 0 / 6 |
| frozen | 6 / 48 | 21 | 1 | 0 / 6 |

Main curve: 13 → 30 → 30. Library 21 → 69 → 117; depth 1 → 3 → 8; 96 self-written macros.

## Tier ladder

| tier | main | plan | matched fixed | fixed | compute |
|---|---:|---:|---:|---:|---:|
| 1 | 1.000 | 1.000 | 1.000 | 1.000 | 1.000 |
| 2 | 1.000 | 1.000 | 1.000 | 1.000 | 0.000 |
| 3 | 1.000 | 1.000 | 1.000 | 1.000 | 0.000 |
| 4 | 1.000 | 1.000 | 1.000 | 1.000 | 0.000 |
| **6** | **1.000** | **1.000** | 0.667 | 0.500 | 0.000 |
| 8 | 0.000 | 0.000 | 0.000 | 0.000 | 0.000 |
| 12 | 0.000 | 0.000 | 0.000 | 0.000 | 0.000 |
| 16 | 0.000 | 0.000 | 0.000 | 0.000 | 0.000 |

## Attribution (the important part)

1. **The alphabet was the binding constraint.** E131's portfolio failed because the learned depth-2
   layer contained only 6 of the 8 concepts, and the top-8 by prior missed one. Completing the
   tier-1 curriculum (one task per concept), pinning the learned alphabet from those solved tasks,
   and deduplicating by function fixed it.
2. **The portfolio is the cause of the extra two solves.** `plan` = 30, `fixed_budget` = 28 at the
   same library and the same 3.44M budget. The only difference is the search frontier.
3. **Meta strategy selection is neutral.** `main` = `plan` = 30. The meta claim is **not**
   supported as the cause; the improvement came from the frontier. This is reported as a tie, not
   as a win.
4. **Compute alone does nothing.** `compute` = 6, the same as frozen. A 3.44M budget without a
   learned library cannot solve a single tier-2 task.

## What this establishes

In this substrate, after vocabulary scaling saturates, the next unit of capability comes from
**which functions the search may use and how deep it may spell with them** — not from more library
entries or more generation time. A complete learned alphabet plus a per-task escalating frontier
raises tier-6 from 2/6 to 6/6 and total sealed solves from 26 to 30.

## What it does not establish

- Tiers 8, 12 and 16 remain at zero. The next ceiling is deeper composition (8+ concepts).
- The run is targeted: `flat` and `random` were not repeated, so the full RSI control claim remains
  E130's. The search claim is self-contained (fixed, fixed_budget, compute).
- One constructed world seed, no replication run, no external reviewer, self-generated key, no
  model, not deployed.
- This is not AGI, not VAGI, and not unbounded RSI.

## Evidence

- Sealed answer commitment `e3d62649…`
- Bundle Merkle `fdb79edf…`, 48 files, Ed25519 fingerprint `41df9d3c5faed78d`
- Independent verifier: **1,743 / 1,743 checks**, imports no CAIN code
- `tests/test_e132_rsi.py`: **17 passed**
- Gates: **14/18**; failures are the missing `flat`/`random` arms, replication, and the stale
  tier-reach metric (tier 6 was already reachable at generation 0 by a collapsed task)

## Path

The next experiment is an 8-concept frontier (8⁸ is too large for exhaustive search; use a 4+4
meet-in-the-middle over the pinned alphabet) and a replication seed. Those were not run here and
are not claimed.
