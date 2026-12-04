# E132 strategy — concept-complete curriculum + pinned alphabet + portfolio

**Claim:** the E130 ceiling was caused by an incomplete single-concept alphabet, not by library
size or generation count. Completing the alphabet and letting the search spell with it should
break the tier-6 ceiling under matched-library, matched-budget controls.

## 1. Three changes

### 1.1 Concept-complete curriculum

The development pool now contains **one tier-1 task per authored concept** (eight tasks total).
`slice_dev` always includes them. The system still learns each concept from its own examples; the
curriculum only guarantees that every concept is exercised *alone*, so the improver can write it
as a reusable macro.

This is the minimal fix for the E131 failure: eight random tier-1 tasks did not guarantee eight
concepts.

### 1.2 Alphabet pinning

After solving the development slice, the improver reads the tier-1 solved programs. Each is a
single concept. Their two-primitive functions are pinned above every other depth-2 macro:

```
prior[alphabet_entry] = 10,000
```

The alphabet is learned, not authored: it comes from the system's own solutions to its own
development tasks. Functional duplicates (`inc∘double` vs `double∘add2`) are collapsed, so one
function cannot occupy two alphabet slots.

### 1.3 Portfolio search

Evaluation runs a per-task escalating portfolio:

| step | frontier | entries | depth | budget |
|---:|---|---:|---:|---:|
| 1 | baseline | top 64, any depth | 3 | 90k |
| 2 | mid | top 16, entry depth ≤ 4 | 4 | 70k |
| 3 | alphabet | top 8, entry depth exactly 2 | 6 | 280k |
| 4 | meet-in-the-middle | all depth-2 macros, 3+3 split | 6 | 3M |

The MITM fallback exists for the case where the pinned alphabet is still slightly wrong: it
searches every learned depth-2 function in two halves and checks `A(B(x)) = y`. It is only reached
when the earlier frontiers fail.

## 2. Arms

| arm | library | frontier | budget | purpose |
|---|---|---|---|---|
| `main` | meta strategy + pinned alphabet | portfolio | 3.44M | full evolved loop |
| `plan` | pairs + pinned alphabet | portfolio | 3.44M | isolates the frontier |
| `fixed` | pairs + pinned alphabet | fixed 64×3 | 150k | E129 baseline |
| `fixed_budget` | pairs + pinned alphabet | fixed 64×3 | **3.44M** | same library, same budget, no portfolio |
| `compute` | frozen (primitives only) | fixed 64×3 | 3.44M | compute without a library |
| `frozen` | none | fixed 64×3 | 150k | no improvement |

`plan` vs `fixed_budget` is the clean frontier test: identical library, identical total budget,
different search policy. `plan` vs `compute` shows that budget without a learned library is
useless. `main` vs `plan` asks whether strategy selection adds anything.

## 3. Success criteria (frozen before the run)

- **Search claim** (`POSITIVE_BOUNDED`) requires `plan` solved > `fixed`, `> fixed_budget`, and
  `> compute`.
- **Meta claim** requires `main` ≥ `plan` and `main` > `fixed`.
- **Tier claim**: tier-6 solved rises from E130's 2/6 to ≥5/6.
- **Ceiling report**: if tiers 8/12/16 remain unsolved, the report says so and identifies the
  remaining constraint.
- No claim of unbounded RSI, AGI or external replication.

## 4. Evidence

Same standard as E129–E131:

- sealed answers committed before the run;
- every program re-applied by an independent verifier;
- tier accuracy, solved counts and emergent tasks recomputed from raw rows;
- macro expansion identity and functional-alphabet records checked;
- `library_used` bound to each generation digest;
- no sealed task id in any improvement record;
- journal chains, Merkle root and Ed25519 signature verified;
- portfolio records checked on every portfolio-arm generation.

The bundle is signed only after the pre-sign verifier passes, then verified again.

## 5. Falsification

- Tier 6 stays ≤2/6: the alphabet fix did not work.
- `plan` ≤ `fixed_budget`: the portfolio adds nothing at matched budget.
- `main` < `plan`: strategy selection hurts.
- Any evidence check fails.

All are published as the result.

## 6. Honesty

Three generations, one constructed world seed, six arms. This is a targeted mechanism experiment,
not a distributional claim. The same team wrote the engine, generator and verifier. No model was
trained or called. No all-day soak is claimed.
