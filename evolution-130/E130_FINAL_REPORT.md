# E130 final report — scaling everything, and hitting the ceiling

**Entity:** FIRME AI CORPORATION
**Date:** 2026-11-21
**AGI status:** NOT ACHIEVED
**Verdict:** **NEGATIVE_OR_PARTIAL.** The open-ended scaling run did not beat the simpler fixed
strategy; the ceiling is reported, not hidden.

## Measured

8 generations × 6 arms × 48 sealed tasks = 2,304 scored task evaluations, 2,640 s.

| arm | sealed solved | library | max depth | tier-6 |
|---|---:|---:|---:|---:|
| fixed (pairs, 64×3) | **28 / 48** | 234 | 12 | **4 / 6** |
| main (meta strategy) | 26 / 48 | 273 | 14 | 2 / 6 |
| flat (no macro-of-macro) | 24 / 48 | 50 | 2 | 0 / 6 |
| compute (frozen, 4 steps) | 17 / 48 | 21 | 1 | 0 / 6 |
| frozen | 6 / 48 | 21 | 1 | 0 / 6 |
| random | 0 / 48 | — | 2 | 0 / 6 |

Main curve: 6 → 25 → 25 → 25 → 25 → 26 → 26 → 26. Library 21 → 273; depth 1 → 14.

## What this means

1. **Vocabulary scaling did not break the ceiling.** The library grew thirteenfold and depth
   reached 14; sealed solves moved by 20 and then stopped. Tiers 8/12/16 stayed at zero.
2. **The meta-improver hurt.** The fixed pair strategy solved 28 and 4/6 tier-6; the meta arm
   solved 26 and 2/6. Strategy selection on a 24-task development probe is noisy, and the `deep`
   strategy admitted longer fragments early that displaced useful pair coverage.
3. **One promotion was rolled back.** Generation 1's main improvement was rejected after
   `dev-t4-0018` regressed. The rollback is evidence the gate works; it is also why the main arm
   lost a generation of library growth.
4. **The binding constraint is not vocabulary volume.** The system had the macros; the fixed
   frontier and the composition coverage were the limits. This is the diagnosis that E131/E132
   act on.

## Gates

9/14. Failures: main does not beat all controls; main does not beat the fixed strategy on tier 6;
one development rollback; no replication run; the meta claim is negative. The signed bundle and
the 4,619-check verifier are in `artifacts/e130/`.

## Honest limits

Constructed domain, one seed, no external reviewer, self-generated key, no model, not deployed.
This is a ceiling result, not an AGI or VAGI claim.
