# E130 strategy — open-ended meta-recursive self-improvement (RSI-2)

**Goal:** find and measure the ceiling of the E129 mechanism by scaling the three things that
actually bound it — the curriculum, the library, and the improvement operator itself — without
weakening the evidence standard.

## 1. The loop

For each generation `g`:

```
EVALUATE   the current engine on the frozen sealed set (answers withheld)
DRAW       a fresh balanced slice of the development pool
SOLVE      the slice with the current engine (research budget, 4 entries)
PROPOSE    candidate libraries under every compression strategy
SELECT     the strategy with the best held-out development-probe score
APPLY      the winning strategy to the real library
GATE       re-solve every probe task the old engine solved; roll back on any regression
PROMOTE    the new library, its prior, and the selected strategy
JOURNAL    the library digest, strategy scores, promotion/rollback, chain head
```

Generation 0 is the frozen baseline. Generation N+1 runs on the library generation N wrote. The
sealed set is read-only and never enters improvement or promotion.

## 2. The artifact

`cain/cain2027/e130/`

| module | responsibility |
|---|---|
| `dsl.py` | 21 total integer primitives; macros are compositions of existing entries, stored as data with their full expansion |
| `tasks.py` | 8-concept vocabulary; 347-task development pool; 48 sealed tasks at tiers 1,2,3,4,6,8,12,16; well-posedness gates |
| `engine.py` | bounded search (3 entries for evaluation, 4 for research) over the top 64 library entries by prior |
| `improve.py` | object-level compression + four meta-strategies + development-probe selection |
| `governance.py` | protected targets, SHA-256 journal, kill switch, Ed25519 signing |
| `campaign.py` | generation loop, arms, promotion/rollback, results, manifest |
| `evidence.py` | README, evidence record, Merkle manifest, signature |
| `cli.py` | `campaign`, `longrun`, `verify`, `selftest` |

## 3. Well-posedness gates

All gates use training rows only.

- Tier ≥ 2: reject if any primitive chain of length ≤ 3 fits. The frozen engine cannot solve the
  task by fitting examples.
- Tier ≥ 4: reject if any chain of ≤ 3 whole concepts fits. Generation-2 reach is not enough.
- Tier ≥ 8: reject if any chain of ≤ 3 concept-pairs fits. The task must need deeper composition
  than generation-2 can express.

The gates are what make the sealed tiers a ladder rather than a label. They are deliberately
conservative: they reject tasks that would be solvable one generation earlier.

## 4. Arms

| arm | writes | strategy | purpose |
|---|---|---|---|
| `main` | yes | selected per generation from 4 strategies | the full meta-RSI loop |
| `fixed` | yes | always `pairs` (E129 operator) | is meta-selection worth anything? |
| `flat` | yes | `pairs`, bodies may only be primitives | does compounding matter, or just more depth-2 vocabulary? |
| `random` | yes | same entry count, sampled uniformly | does directedness matter? |
| `frozen` | no | — | is any gain repeated evaluation? |
| `compute` | no | frozen library, 4 entries / 400k budget | is any gain just more search? |

All arms run 8 generations on the same sealed set. The fixed arm is the meta control; the other
four are the RSI controls.

## 5. Meta-selection

The selector never sees sealed data. For each strategy it:

1. copies the current library and prior;
2. admits up to 48 candidate macros under that strategy;
3. evaluates the resulting library on 24 held-out development probe tasks at 3 entries / 55k;
4. scores `(solved_tasks, -evaluations)`.

The highest score wins. Ties favour fewer evaluations. The winner is recorded with all four
scores, so a reviewer can see whether the choice was close or decisive.

This is the falsifiable meta claim: **main beats fixed**. If it does not, the meta claim is
negative, regardless of how well the object-level loop does.

## 6. Controls and confounds

- **Compute.** The compute arm has more search than main (4 entries, 400k) and no library growth.
- **Random vocabulary.** The random arm adds the same number of entries as main at generation 1.
- **Directed vs compounding.** The flat arm is directed but cannot compose macros, so its depth
  stays 2.
- **Fixed operator.** The fixed arm is the same object-level loop with E129's operator and no
  meta-selection cost.
- **Meta overhead.** Probe selection costs about 4 strategies × 24 tasks × 55k evaluations per
  generation. It is recorded; the final report states the overhead rather than hiding it.

## 7. Success criteria (frozen before the run)

- **RSI claim** (`POSITIVE_BOUNDED`) requires: self-written macros; depth growth; emergent sealed
  tasks; main beats frozen, flat, random and compute; no development regression; protected targets
  refused.
- **Meta claim** (`POSITIVE_BOUNDED`) requires: main beats the fixed-strategy arm; controls
  complete.
- **Ceiling report**: if final solved equals the previous generation, or the library bound is
  reached, the report says so and identifies the binding constraint.
- **No claim** of unbounded RSI, AGI, VAGI, external replication or production readiness.

## 8. Evidence standard

The bundle is issued only if its own pre-sign verifier passes, then the signed bundle is verified
again. The verifier:

1. re-hashes the sealed answer key against the commitment;
2. re-applies every recorded program to the sealed inputs and re-scores it;
3. recomputes every tier accuracy, solved count and emergent task;
4. checks every macro's expansion identity;
5. binds `library_used` to each generation's recorded digest and size;
6. checks generation-to-generation continuity and monotonic growth;
7. checks that no improvement record names a sealed task;
8. checks that the selected meta-strategy has the best development-probe score;
9. walks every journal hash chain;
10. verifies the Merkle root and Ed25519 signature, and rejects unlisted files.

A tampered copy fails, and the test suite includes that case.

## 9. Runtime and repetition

The measured campaign is 8 generations × 6 arms × 48 sealed tasks. A second seed is run separately
for direction replication (main and fixed only). The continuous mode (`longrun`) runs complete
campaigns back to back with fresh seeds; it is not an all-day soak unless one is actually run, and
the report will say which happened.
