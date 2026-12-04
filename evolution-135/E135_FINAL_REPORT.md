# E135 final report — tier 8, two seeds, full controls

**Entity:** FIRME AI CORPORATION
**Date:** 2026-11-21
**AGI status:** NOT ACHIEVED
**Verdict:** **POSITIVE_BOUNDED_RSI.** A governed, bounded recursive self-improvement loop solved
**35/48** sealed tasks, including **5/6** tier-8 tasks, with a full control suite. The direction
repeated on a second world seed. This is **not** unrestricted RSI.

## Measured (seed 130, 2 generations × 8 arms × 48 sealed tasks, 526.6 s)

| arm | solved | note |
|---|---:|---|
| main | **35 / 48** | meta strategy + pinned alphabet + portfolio |
| plan | **35 / 48** | portfolio only — the gain is the frontier |
| fixed / fixed_budget | 22 / 48 | same library, old frontier |
| flat | 22 / 48 | no macro-of-macro |
| random | 15 / 48 | undirected vocabulary |
| compute | 6 / 48 | frozen library, matched nominal budget |
| frozen | 6 / 48 | no improvement |

Tier ladder (main): T1–T6 **1.000**, T8 **0.833 (5/6)**, T12 **0.000**, T16 **0.000**.

Replication on world seed 131 (main/plan/fixed): main **35/48**, tier-8 **5/6** — the direction
repeats.

## What actually changed

1. **The reversed-halves bug.** E133's 4+4 MITM verified `A(B(x)) = y` but returned the chain as
   `A+B`, which the engine applied as `B(A(x))`. Every tier-8 row labelled `SOLVED` scored **0/10**.
   E133 is a negative diagnosis, not a tier-8 success.
2. **Order fixed.** E135 returns `B+A`, so the recorded chain is the chain that was verified.
3. **Active identifiability.** Random rows do not identify an 8-concept chain: 40–95 chains fit
   32–48 rows and disagree on the query. E135's generator adds only the inputs that separate the
   remaining hypotheses until they agree with the true query answers. The learner still sees only
   rows; the generator uses the true program to choose informative inputs.
4. **Full controls.** E135 repeats `flat` and `random`, so the RSI claim is self-contained.

## Claims

- RSI: **POSITIVE_BOUNDED** — main beats flat (22), random (15), compute (6) and frozen (6), with no
  development regression and protected targets refused.
- Search: **POSITIVE_BOUNDED** — plan 35 vs same-library matched-budget fixed 22 and baseline 22.
- Meta: **NEGATIVE** — main = plan = 35. Strategy selection adds nothing; the frontier does the work.
- Replication: direction repeats on seed 131.
- One tier-8 task **abstains** (huge intermediate values / MITM cap); it is not counted as solved.
- Tiers 12 and 16 remain **0/6**.

## Evidence

- Bundle `artifacts/e135` (public copy `clawx-site/evidence/e135-rsi-2026-11-21/`)
- Sealed commitment `80568f15…`; Merkle `5304cc95…`; Ed25519 fingerprint `7f6202f1a58f729b`
- Offline verifier: **1,548 / 1,548** checks, imports no CAIN code
- Tests: `tests/test_e135_rsi.py`; the reversed-half bug is fixed and covered
- E135 is signed only after its pre-sign verifier passes, then verified again

## Honest limits

- Constructed eight-concept integer domain; no model trained; one team wrote engine, generator and
  verifier; no external reviewer; no third-party audit; self-generated key; not deployed.
- Active identifiability uses the true program to choose informative inputs; the learner never sees
  the program or the answers, but this is a stronger curriculum than random rows.
- Tier 12 (12 concepts) and tier 16 are not solved. The next lever is a deduplicated 8+4 or 6+6
  search over the learned alphabet, not more generations.
- **This is not unrestricted RSI, AGI or VAGI.** It is the measured maximum of this governed
  substrate.
