# E129 deep dive — what CAIN-42 actually had for recursive self-improvement

**Date:** 2026-11-21
**Scope:** the repository at `be3494d96` plus the working tree.
**AGI status:** NOT ACHIEVED. Nothing in this document changes that.

## 1. What the industry means by RSI

Recursive self-improvement (RSI) is the claim that a system can improve itself, and that the
improved system is better at producing the next improvement, so capability compounds across
generations. The strong form (a Gödel machine that rewrites any part of itself after proving the
rewrite is beneficial) is not implemented anywhere in this repository and is not implemented here.

The measurable, weaker form has five requirements:

1. a **mutable artifact** the system can actually change (code, policy, library, weights);
2. an **improver** that writes the change, using the system's own capability rather than a human;
3. a **held-out evaluator** the improver cannot see or edit;
4. **compounding**: generation N+1 starts from generation N's artifact, so gains accumulate;
5. **controls** that separate self-improvement from more compute, random change, and one-shot
   tuning.

Most "self-improving agent" demos fail (3) or (5). CAIN-42's own history shows both failure modes.

## 2. What exists today, verified in-repo

| Line | What it is | What it actually demonstrated | What it did not do |
|---|---|---|---|
| **E95** `cain/cain2027/e95/` | Recursive intelligence improvement engine | A measured weakness (atom-only harness 0/90 composition) → five candidates → two rejected → one promoted → **79/90** on a frozen held-out set | One improvement cycle, harness configuration only; the report itself says "not unrestricted recursive self-improvement" |
| **E124** `artifacts/e124/self_improvement/results.json` | "30 governed self-improvement candidates" | 30 search-policy knob candidates across 10 targets; **0 promoted**; `AWAITING_HUMAN_APPROVAL` | Knobs only ("search-policy knobs only"), no code or vocabulary written by the system, no compounding |
| **E125** `cain/cain2027/e125/` | Sealed generalization engine + challenge generator | A real sealed harness (commitment, 300 instances, 7 arms), continual learning, transfer, causal worlds | The E124 headline (0.9786) did **not** replicate on fresh variants (0.855 vs 0.925 compute-matched) |
| **E127-A/B** `artifacts/e127*` | Cross-validation hypothesis selection, then a compute-matched control | E127-A looked positive; E127-B gave the random-order control the same evaluation count and the gain **dissolved** (`GAIN_WAS_COMPUTE`) | A genuine capability gain over compute |
| **E79/E80** `cain/cain2027/e79`, `docs/evolution-80` | Model-backed collective intelligence, routing, collaboration | Real local model calls, measured negative results for collaboration | Any RSI loop |

### The honest baseline

Before E129, CAIN-42 had a **governed self-improvement scaffold**: candidate generation, sealed
evaluation, promotion gates, rollback, evidence. It did **not** have a demonstrated compounding
loop. The only recursive behavior on record was E95's single cycle: observe a measured weakness,
generate candidates, reject some, promote one, verify on a frozen split.

Two lessons from E125/E127 are load-bearing for E129:

- A sealed split only means something if the **sealed rule is inferable from the training rows**
  and the answer key is withheld. E125 shipped a regression test for exactly this.
- Any apparent gain must be compared against a **compute-matched** control. E127-B is the
  cautionary tale: the "improvement" was more hypothesis evaluations.

## 3. Why "just let the model rewrite its own code" is not the next step

1. **Unmeasurable.** If the system can edit its evaluator, answer key or verifier, any reported
   number is meaningless. E129 therefore protects those targets.
2. **Unbounded blast radius.** Arbitrary generated Python in the decision path turns the evaluator
   into an attack surface. E129 restricts self-modification to a small, total, inspectable
   program substrate.
3. **Confounded by compute.** A bigger search is not self-improvement. E129 holds the search
   depth fixed (3 entries) and changes only the library.
4. **No compounding without a substrate.** Tuning a knob once is not recursion. E129's generation
   N+1 runs on artifacts that generation N wrote.

## 4. The gap E129 closes

E129 implements the weak, measurable form end to end:

- the artifact is an **executable program library** the engine runs on;
- the improver is the **engine's own search**, applied to development tasks;
- the evaluator is a **sealed set whose answers were committed before the run** and never passed
  to the engine;
- compounding is structural: a macro written at generation N is a **single step** at generation
  N+1, so a fixed 3-step search reaches twice as many primitive operations;
- controls are frozen (no writes), random (same number of entries, not failure-driven), flat
  (directed writes that may only compose primitives, so depth cannot compound), and compute
  (frozen library, more search).

The measured result is in `artifacts/e129/` and summarised in `E129_FINAL_REPORT.md`. It is
bounded, constructed-domain, and internally verified — not AGI, not VAGI, not unrestricted RSI.
