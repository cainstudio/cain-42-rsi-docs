# E131 final report — the portfolio hypothesis, and why the run is a diagnosis

**Entity:** FIRME AI CORPORATION
**Date:** 2026-11-21
**AGI status:** NOT ACHIEVED
**Verdict:** **PARTIAL_RUN / NEGATIVE.** The search-portfolio intervention did not beat the fixed
frontier in the campaign, and one arm was invalidated by a harness bug. The root cause is
identified and fixed in E132.

## Measured (targeted run, 5 arms, 4 generations, 649 s)

| arm | sealed solved | note |
|---|---:|---|
| fixed (pairs, fixed frontier) | **27 / 48** | baseline |
| main (meta strategy + portfolio) | 25 / 48 | no gain |
| plan (pairs + portfolio) | **8 / 48** | **invalid**: the arm was omitted from the improvement branch, so it never learned a library |
| compute (frozen + 3.44M) | 6 / 48 | no library, no capability |
| frozen | 6 / 48 | baseline |

The signed bundle verifies (1,932 checks), but the `plan` arm's 8/48 is a harness bug, not a
capability result. It is labelled as such.

## The real finding

The portfolio's unit case worked: a tier-6 task the fixed frontier could not solve was solved by
the concept-layer plan in 168k evaluations. The campaign did not reproduce it because the learned
depth-2 layer was **not the eight concepts**:

- 27 depth-2 macros were learned;
- the top-8 by learned prior contained **6 of the 8** authored concepts;
- one failing tier-6 task needed `inc∘double`; the equivalent `double∘add2` existed but ranked 9th;
- a meet-in-the-middle over all 27 was too large.

With a complete, pinned eight-concept alphabet, a direct check solved **all six tier-6 tasks**
(33k–200k evaluations). That is the intervention E132 runs as a campaign.

## Honest reading

E131 is a **negative result with a precise diagnosis**: the frontier hypothesis was not wrong, but
the alphabet it searches was incomplete, and a harness bug invalidated the isolation arm. It is not
evidence that the portfolio works, and it is not evidence that it cannot work. E132 is the
corrected experiment.

## Limits

Targeted run, one seed, constructed domain, same-team verifier, self-generated key, no model, not
deployed. No AGI/VAGI claim.
