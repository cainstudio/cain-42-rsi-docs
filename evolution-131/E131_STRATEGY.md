# E131 strategy — spending the search budget on depth

**Claim under test:** after vocabulary scaling saturates, the next unit of capability comes from
choosing the **search frontier per task**, not from adding more macros or more generations.

## 1. The intervention

The engine keeps the E130 library and improver. Evaluation changes from a fixed frontier to a
per-task portfolio:

| step | frontier | entries | depth | budget |
|---:|---|---:|---:|---:|
| 1 | baseline | top 64, any depth | 3 | 90k |
| 2 | mid layer | top 16, entry depth ≤ 4 | 4 | 70k |
| 3 | alphabet | top 8, entry depth exactly 2 | 6 | 280k |
| | **total** | | | **440k** |

The frontiers run in order. The first solve wins. Easy tasks stay cheap; hard tasks escalate.

Why the last frontier works: a tier-6 task is six concepts. With the eight depth-2 concept macros
the system wrote at generation 0, a 6-deep search is 8⁶ = 262,144 chains. The 280k share can
exhaust it. The fixed 64 × 3 frontier cannot reach six concepts at all.

## 2. Arms

| arm | library | search | purpose |
|---|---|---|---|
| `main` | meta strategy | portfolio | full evolved loop |
| `plan` | `pairs` only | portfolio | isolates the search intervention |
| `fixed` | `pairs` only | fixed 64×3, 150k | E129/E130 baseline |
| `compute` | `pairs` only | fixed 64×3, **440k** | is the gain just more compute? |
| `frozen` | none | fixed 64×3 | is any gain repeated evaluation? |

The `plan` arm is the clean test: same library, same improver, different frontier. The `compute`
arm gets the **same total budget** as the portfolio on the old frontier, so a win by the portfolio
cannot be explained by budget alone. `main` then asks whether strategy selection adds anything on
top.

## 3. Success criteria (frozen before the run)

- **Search claim** (`POSITIVE_BOUNDED`) requires `plan` solved > `fixed` solved **and**
  `plan` solved > `compute` solved.
- **Meta claim** requires `main` ≥ `plan` and `main` > `fixed`.
- **Ceiling report**: if the portfolio still cannot reach tiers 8/12/16, the report says so and
  identifies the remaining constraint (coverage of deeper chunks, or the 440k budget).
- No claim of unbounded RSI, AGI or external replication.

## 4. Evidence

The bundle follows the E129/E130 standard:

- sealed answers committed before the run;
- every recorded program re-applied by an independent verifier;
- tier accuracy, solved counts and emergent tasks recomputed from raw rows;
- macro expansion identity checked;
- `library_used` bound to each generation's digest;
- no sealed task id in any improvement record;
- journal chains walked;
- Merkle manifest and Ed25519 signature verified;
- **portfolio records checked**: every portfolio-arm generation must carry its frontier list.

A tampered copy fails. The pre-sign verifier must pass before the bundle is signed, and the signed
bundle is verified again.

## 5. What would falsify the intervention

- `plan` ≤ `fixed`: the portfolio did not help.
- `plan` ≤ `compute`: any gain is explained by the larger budget, not by depth.
- `main` < `plan`: the meta strategy hurt.
- Tier 6 stays at ≤2/6: the concept-layer plan did not reach the tasks.
- Any sealed task in an improvement record, a macro expansion mismatch, or a broken journal.

All of these are reported as the result, not hidden.

## 6. Runtime and honesty

The targeted run is 4 generations × 5 arms × 48 sealed tasks. It is a **targeted** experiment:
it does not repeat E130's flat/random controls, so the full RSI control claim remains E130's.
The E131 report states that explicitly and does not borrow E130's gates.

Portfolio evaluation is expensive (up to 440k candidate evaluations per task). The run time is
reported. No multi-hour or all-day soak is claimed.
