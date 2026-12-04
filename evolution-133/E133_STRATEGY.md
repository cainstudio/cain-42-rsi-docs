# E133 strategy — an eight-concept frontier and a self-contained control suite

**Claim:** the depth-8 ceiling is a frontier problem, not a vocabulary problem. A 4+4
meet-in-the-middle over the **pinned, self-written eight-concept alphabet** solves tier-8 tasks
that the six-concept frontier cannot, under matched-library and matched-budget controls.

## 1. The change

The engine gains one portfolio step:

| step | frontier | entries | depth | budget |
|---:|---|---:|---:|---:|
| 1 | baseline | top 64, any depth | 3 | 90k |
| 2 | mid | top 16, entry depth ≤ 4 | 4 | 70k |
| 3 | concept layer | top 8 concepts | 6 | 280k |
| 4 | MITM 3+3 | the pinned alphabet | 6 | 300k |
| 5 | **MITM 4+4** | the pinned alphabet | **8** | **20M pairs** |

The 4+4 step enumerates 8⁴ = 4,096 prefix and suffix chains, computes the 4,096 suffix output
vectors, filters prefixes on row 0, and verifies survivors on all 16 rows. It is deterministic and
returns the first match in a fixed order. The vectorised join runs in 5–15 s per tier-8 task.

The MITM searches **only the pinned alphabet** (the eight depth-2 macros the system wrote from its
tier-1 solutions). It does not search the 27 raw depth-2 fragments, and it does not invent concepts.

## 2. Arms (full control suite)

| arm | library | frontier | budget | purpose |
|---|---|---|---|---|
| `main` | meta strategy + alphabet | portfolio | 20.74M | full loop |
| `plan` | pairs + alphabet | portfolio | 20.74M | isolates the frontier |
| `fixed` | pairs + alphabet | fixed 64×3 | 150k | E129/E130 baseline |
| `fixed_budget` | pairs + alphabet | fixed 64×3 | 20.74M | matched budget, no portfolio |
| `flat` | primitive pairs only | fixed 64×3 | 150k | is macro-of-macro needed? |
| `random` | same entry count, undirected | fixed 64×3 | 150k | is directedness needed? |
| `compute` | primitives only | fixed 64×3 | 20.74M | is compute alone enough? |
| `frozen` | none | fixed 64×3 | 150k | repeated evaluation? |

The E133 run is **self-contained**: unlike E132, it repeats `flat` and `random`, so the RSI claim
does not borrow E130's controls.

## 3. Success criteria (frozen before the run)

- **Search claim** (`POSITIVE_BOUNDED`): `plan` > `fixed`, `fixed_budget`, and `compute`.
- **RSI claim** (`POSITIVE_BOUNDED`): `main` > `flat`, `random`, `frozen`, `compute`; controls
  complete; no development regression; protected targets refused.
- **Tier-8 claim**: main/plan solve ≥1 tier-8 task and beat the fixed frontier on tier 8.
- **Meta claim**: only positive if `main` > `plan`; a tie is reported as neutral.
- **Replication**: a second seed repeats the direction (main/plan > fixed) or the replication is
  reported as failed.

## 4. Evidence

- Sealed answers committed before the run.
- Every recorded program re-applied by the independent verifier; tier accuracy, solved counts and
  emergent tasks recomputed from raw rows.
- Macro expansion identity; pinned alphabet recorded; `library_used` bound to each generation
  digest; no sealed task id in any improvement record; journal chain; Merkle root; Ed25519
  signature; unlisted files rejected.
- Portfolio and alphabet records checked on every portfolio-arm generation.
- A tampered copy fails.

The bundle is signed only after the pre-sign verifier passes, then verified again.

## 5. Falsification

- Tier 8 stays 0: the 4+4 frontier did not work.
- `plan` ≤ `fixed_budget`: the gain is budget, not frontier.
- `main` ≤ `flat` or `random`: the library/loop did not matter.
- `main` < `plan`: meta selection hurts.
- Any evidence check fails.

All are published as the result.

## 6. Honesty

Constructed eight-concept domain, three generations, one main seed plus a separate replication
seed. No model, no external reviewer, no third-party audit, no deployment. Tier 12/16 are not
claimed. No all-day soak is claimed.
