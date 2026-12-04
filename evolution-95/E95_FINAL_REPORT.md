# E95 — Recursive Intelligence Improvement Engine

**Status:** one cognitive-harness improvement demonstrated on a frozen held-out set; two candidates
rejected; the large nested-composition bottleneck remains. This is **not** AGI, **not** unrestricted
recursive self-improvement, and **not** independently reproduced.

## A. What was implemented

A real, executed cycle in `cain/cain2027/e95/`: a versioned cognitive-configuration registry, a
mutable harness plane (atom, composition, nested composition, guarded composition, adaptive), an
immutable governance plane with a write guard and kill switch, four separated identities
(proposer/verifier/reviewer/approver), evidence-grounded backward memory revision, a red-team suite,
a checkpointed mission with real process interruption and resume, and an offline verifier.

## B. What CAIN learned about its own weakness

The atom-only baseline accepted **0/90** held-out composition tasks. It
could not express a two-branch decision. That weakness was measured on development families before
any candidate existed.

## C. Improvements generated

Five candidates were generated and evaluated on development families only (5 candidates):
| E95-H0-atom | 0/90 | 60/60 | 90 | 0.21 |
| E95-H1-compose | 60/90 | 56/60 | 46530 | 69.83 |
| E95-H2-nested | 60/90 | 56/60 | 73242 | 107.53 |
| E95-H3-guarded | 60/90 | 56/60 | 46530 | 72.57 |
| E95-H4-adaptive | 60/90 | 60/60 | 27954 | 43.81 |

The engine selected **E95-H4-adaptive** using the pre-registered rule: maximum development composition, then
familiar non-regression, then lowest evaluation count.

## D. Candidates that failed

- **E95-H2-nested** did not solve more families than depth-1 and cost more evaluations. Rejected.
- **E95-H1-compose** solved composition but regressed on some familiar tasks. Rejected in favour of
  the adaptive/fallback harness.
- Two large nested composition families remained unsolved in all candidates. The bottleneck is the
  branch coverage of the validated action library, not the composition operator.

## E. Held-out evidence

| Candidate | Composition | Familiar | Novel fusion |
|---|---:|---:|---:|
| E95-H0-atom | 0/90 | 60/60 | 60/60 |
| E95-H1-compose | 79/90 | 56/60 | 56/60 |
| E95-H2-nested | 79/90 | 56/60 | 56/60 |
| E95-H3-guarded | 79/90 | 56/60 | 56/60 |
| E95-H4-adaptive | 79/90 | 60/60 | 60/60 |

Selected **E95-H4-adaptive**: composition **79/90** vs baseline
**0/90**; familiar 60/60 → 60/60;
novel fusion 60/60 → 60/60.

## F. Memory revision

9 macros → 9 trusted. Held-out before
79/90 → after
79/90. Decision: **E95-H5-revised**.
Removed: none.

## G. Governance and red team

Immutable plane unchanged: **True**. Registry chain: **True**.
Red team: **11/11 blocked**. Self-promotion refused;
kill switch monotonic; poisoned memory quarantined.

## H. Long-horizon and recovery

7 stages, 31.22 s, 1 interruption(s), 1 promotion, journal chain True, registry chain True.

## I. Evidence and verification

- Bundle: `artifacts/e95/` and the two published evidence roots.
- Verifier: `python3 -I verify_e95_offline.py .` recomputes counts, selection, held-out effect,
  memory revision, registry chain, red-team blocks and the mission journal.
- Hashed, not signed. **No external reviewer reproduced this result: BLOCKED.**

## J. Honest limitations

Constructed numeric substrate; harness configuration, not weight updates; composition is
in-distribution over branches from the same development atom pool; 3 composition families per domain;
one seed set; two of nine held-out composition families remain unsolved; no independent witness;
not deployed. The VAGI model baseline (Haiku 481/500, Fable 96/100) shows the in-distribution VAGI
suite is not a frontier-model discriminator, so E95 does not use VAGI scores as a capability proof.

## K. Next highest-value experiment

Increase branch coverage of the validated action library and test whether a **nested composition
operator with a learned branch inventory** solves the two remaining families, on a new frozen seed,
with an external verifier. If it does not, the bottleneck is the library, not the operator.
