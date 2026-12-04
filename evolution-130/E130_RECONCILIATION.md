# E130 Numbering and Evidence Reconciliation

**Date:** 2026-11-21T18:55Z
**Entity:** FIRME AI CORPORATION
**Requested:** E130 Open-Ended Recursive Intelligence Frontier
**Finding:** **E130 already exists in the working tree.** A duplicate E130 would overwrite another
session's uncommitted work and violate the mission's own preservation rule.

## Current canonical state

- **Latest committed HEAD:** `cba8ec8e6` — *E128 + E129: Unified AGI–RSI Intelligence Organism*.
- **Uncommitted E130–E136 work** is present from the other OpenCode session:
  - `cain/cain2027/e130 … e136/`
  - `scripts/e130 … e136/`
  - `artifacts/e130 … e136/`
  - `config/e130_rsi.json … e136_rsi.json`
  - `tests/test_e130_rsi.py … test_e136_rsi.py`
- No later committed evolution exists in git beyond `cba8ec8e6`.
- E136 is the latest working-tree unit and its tier-12 campaign was marked **RUNNING** in the
  coordination file; no tier-12 campaign number is published until its signed bundle verifies.

## What E130 actually measured

From `artifacts/e130/results.json` / `README.md`:

| Item | Value |
|---|---|
| Verdict | **NEGATIVE_OR_PARTIAL** |
| Elapsed | 2,640.079 s |
| Gates | **9/14** |
| Main | 26/48 |
| Fixed control | 28/48 |
| Meta-improver | hurt; generation 1 rolled back on `dev-t4-0018` |
| Negative result | preserved |

E130 is not a success and must not be relabelled. It is a negative/partial diagnosis.

## Later RSI evidence

- **E132:** PARTIAL_RUN, 14/18 gates; main 30/48 vs matched fixed 28/48; tier-6 1.000 vs 0.500;
  tiers 8/12/16 = 0.000; 1,740/1,740 checks.
- **E135:** POSITIVE_BOUNDED, 20/20 gates; main 35/48, tier-6 6/6, tier-8 5/6, tiers 12/16 = 0/6;
  1,551/1,551 checks; seed-131 replication 35/48, tier-8 5/6. Constructed eight-concept domain.
- **E136:** corrected half-order + active identifiability; tier-12 unit solved one task 10/10;
  campaign was running. Not yet a published tier-12 result.

## Why this matters

The E130 request asks for branching ancestry, 3,000 trials, tier-12/16, external reproduction,
cross-domain transfer and a full public observatory. E130 in the tree tested a narrower scaled
curriculum and returned NEGATIVE_OR_PARTIAL. Starting a second "E130" with a different design
would:

1. overwrite/confuse another session's uncommitted implementation;
2. create two incompatible E130 evidence lineages;
3. violate "never silently rewrite historical evidence" and "do not duplicate/misnumber";
4. make the public registry contradictory.

## Correct next identifier

- **E136 remains the current working-tree frontier until its campaign and bundle verify.**
- The next legitimate identifier after E136 is **E137**.
- E137 may implement the open-ended branching/cross-domain mission, but only after E136 is either
  committed with a verdict or explicitly quarantined.
- E130 remains the canonical **negative/partial** scaled-RSI result.

## Required handoff before E137

1. Other session commits or quarantines E136 with a signed bundle and offline verifier result.
2. Reconcile E135/E136 cards in the top evidence panel and `labs.html`.
3. Preserve the 48-hour soak status: current run `soak-multiregion-48h-2026-11-21b` is **RUNNING**;
   PASS is not claimed.
4. Freeze an E137 preregistration before any confirmatory run.
5. Do not count E136 inherited work as free compute.

## Status

**E130: ALREADY EXISTS — NEGATIVE_OR_PARTIAL, NOT DUPLICATED.**
**E137: NOT STARTED — BLOCKED ON E136 COMMIT/QUARANTINE HANDOFF.**
**AGI: NOT ESTABLISHED. RSI: EXPERIMENTAL / BOUNDED.**
