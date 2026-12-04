# E129 strategy — a governed, measurable recursive self-improvement loop

**One sentence:** hold the search depth fixed, let the system write new executable vocabulary from
its own solved programs, and measure whether the next generation solves sealed tasks the previous
one provably could not — against frozen, random, flat and compute controls.

## 1. Why this is a real RSI loop, in the narrow sense

At generation `g` the engine runs a fixed enumerative search of at most **3 library entries**. Its
reach in primitive operations is therefore `3 × max_entry_depth(g)`. The improver writes macros
from its own solutions; a macro's depth is the sum of its body's depths. So:

| generation | library | max entry depth | reach (primitive ops) |
|---|---:|---:|---:|
| 0 | primitives only | 1 | 3 |
| 1 | + depth-2 macros | 2 | 6 |
| 2 | + depth-4 macros | 4 | 12 |
| 3 | + depth-8 macros | 8 | 24 |

The search budget does not change. The program that runs generation N+1 is written by generation
N. That is the recursive step.

This is library learning in the DreamCoder tradition, not a Gödel machine. It is honest to call it
**self-extending policy synthesis**, and it satisfies the five requirements in the deep dive.

## 2. The substrate

`cain/cain2027/e129/dsl.py`

- 21 total integer primitives (`inc`, `double`, `mod3`, `digitsum`, `clamp09`, …).
- An **entry** is either a primitive or a macro. A macro is a tuple of existing entry names.
- Every macro carries its full primitive expansion. No `exec`, no generated source, no I/O.
- `Library.add_macro` refuses unknown members, bodies shorter than 2, duplicate functions, and any
  composition whose expansion does not reproduce the composition on 12 probe inputs.
- `Library.remove` is dependency-safe and can never remove a primitive.

Why data instead of generated code: the library can be hashed, diffed, replayed, bounded and
rolled back, and the evaluator never executes arbitrary generated text.

## 3. The task world

`cain/cain2027/e129/tasks.py`

- A fixed vocabulary of **8 two-primitive concepts**.
- A task is a chain of `K` concepts (2K primitive applications) applied to an integer.
- The learner sees 16 examples and 10 fresh query inputs; the answers are withheld.
- **Development** tasks are a curriculum covering the whole vocabulary: 4 at K=1, one well-posed
  pair per concept at K=2, 8 at K=3, 16 at K=4, 8 at K=6.
- **Sealed** tasks are fresh chains at K = 1, 2, 3, 4, 6, 8 (8 tasks per tier, 48 total), with a
  different seed.

Two well-posedness gates, both using training rows only:

- For K ≥ 2, reject if any primitive chain of length ≤ 3 fits. The frozen engine is therefore
  *provably* unable to solve tiers 2+ by fitting examples; it is outside its hypothesis class.
- For K ≥ 4, reject if a chain of ≤ 3 whole concepts fits, so the task is not already reachable by
  the generation-1 vocabulary.

The sealed answer key is hashed with SHA-256 and the digest is written **before** the first run
(`artifacts/e129/preregistration.json`). The engine never receives it.

## 4. The improver

`cain/cain2027/e129/improve.py`

```
for each development task:
    solve it with the engine, allowing 4 search entries and a larger budget
collect the solved programs
count adjacent pairs across distinct solved programs
admit the highest-ranked pairs as macros (support, then expanded depth)
seed the prior of admitted macros so they are tried early
```

Nothing in the operator knows the concept vocabulary, the tier of a task, or the sealed set. It
sees only development programs it produced itself.

The operator is reused unchanged at every generation. At generation 1 it writes depth-2 macros;
at generation 2 those macros appear inside its own solutions and it writes depth-4 macros; at
generation 3, depth-8. That is the compounding.

## 5. Promotion, governance, rollback

`cain/cain2027/e129/governance.py`

- **Protected targets**: the verifier, the task generator, the campaign, the evidence builder, the
  committed answer key. A proposal naming any of them raises `Refused`. The run records two live
  refusals as evidence.
- **Development-only promotion gate**: after a batch is admitted, the campaign re-solves every
  development task the previous engine could solve. If any regresses, the batch is rolled back and
  the event is journaled.
- **Append-only SHA-256 journal** per arm. A write that does not link to the current head raises
  `ChainBroken`.
- **Kill switch** checked between generations.
- **Library bound** (96 entries). A generation that reaches the bound admits nothing and says so;
  this is a declared resource limit, not a hidden failure.

The sealed answers never enter promotion. This is the line that keeps the measurement honest.

## 6. Controls

| arm | what changes | what it tests |
|---|---|---|
| `main` | directed macros, macros may contain macros | the full loop |
| `frozen` | nothing | is any gain just repeated evaluation? |
| `random` | same number of new entries, sampled uniformly | does directedness matter? |
| `flat` | directed macros, but bodies may only be primitives | does *compounding* matter, or just more depth-2 vocabulary? |
| `compute` | frozen library, 4 search entries and 400k budget | is any gain just more search? |

All arms run the same number of generations (4) on the same sealed set. The compute arm has more
search than the main arm, so a compute explanation is ruled out directly.

## 7. Evidence design

`artifacts/e129/`

- `preregistration.json` — frozen protocol and SHA-256 commitment.
- `answers.json` — sealed answers, committed before the run.
- `dev_public.json`, `sealed_public.json` — exactly what the engine saw (no answers).
- `arms/<arm>/generation_XX.json` — `library_used` (the library the generation ran on),
  `library` (post-promotion), prior, record.
- `arms/<arm>/summary.json`, `rows.jsonl` — every per-task row.
- `results.json` — curves, controls, gates, verdict, saturation.
- `manifest.json`, `manifest.sig` — Merkle root over the bundle and Ed25519 signature.
- `verify_e129_offline.py` — imports no CAIN code.

The verifier does not trust the report. It:

1. re-hashes the answer key against the commitment;
2. re-applies **every recorded program** to the sealed inputs and re-scores it;
3. recomputes every tier accuracy, solved count and the emergent-task set;
4. checks every macro's expansion identity;
5. checks `library_used` digest, size and generation-to-generation continuity;
6. checks that no improvement record mentions a sealed task;
7. walks the journal hash chain;
8. verifies the Merkle root and the Ed25519 signature;
9. detects unlisted files.

A tampered copy fails (covered by `tests/test_e129_rsi.py`).

## 8. What would falsify the claim

- No sealed task solved after generation 0 → no emergent capability.
- Library depth flat → no compounding.
- Main not better than frozen, random, flat or compute → the gain is compute or generic vocabulary.
- A development regression that cannot be rolled back → the loop is unsafe.
- A protected-target write succeeding, or a broken journal → the measurement is compromised.
- A verifier that cannot recompute the headline numbers from raw rows → the evidence is not evidence.

## 9. Running it for longer

```bash
# one campaign, all controls
python3 -m cain.cain2027.e129.cli campaign --seed 128 --generations 4

# continuous mode: complete campaigns back to back, fresh world each epoch,
# per-epoch bundles, a KILL file checked between epochs
python3 -m cain.cain2027.e129.cli longrun --hours 8 --epochs 24
```

`longrun` writes `artifacts/e129/campaigns/epoch-NNN/` and a `longrun.json` index. Each epoch is
self-verifying before it is issued; a failing epoch stops the run rather than emitting a bundle.

The 2026-11-21 measurement ran **4 generations × 5 arms × 48 sealed tasks = 960 scored task
evaluations** in **540.5 s** of actual wall clock. The longer continuous mode is implemented and
exercised structurally, but a multi-hour run was **not** completed in this session; do not describe
this as an eight-hour soak.
