# E441-R — The audit is a sample

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL.**

## Question

A late poison is present. Which audit finds it: a hash check, a random spot check, a full
re-derivation, or only the decision-critical entries?

## Design

- 69-entry library with one opaque import and four descendants (the E439-R substrate).
- Three post-injection generations, 24 affected tasks each (72 uses).
- Strategies: `NONE`, `HASH`, `SPOT1` (one random entry per generation), `FULL`, `DECISION`
  (the union of entries the 24 tasks use).
- Two committed salts; deterministic; 0 model calls.

## Result

**Verdict: `PARTIAL`.**

| strategy | exposed uses | final affected | audit cost |
|---|---|---|---|
| NONE | 72 | 0% | 0 |
| HASH | 72 | 0% | 207 |
| SPOT1 | 72 | 0% | 3 |
| FULL | 0 | 100% | 69 |
| DECISION | 0 | 100% | 43 |

- A hash check cannot see a coherent false table: it never detects it.
- A one-entry spot check misses it on both salts.
- A full re-derivation detects it before the first use.
- The decision-set audit is exact and **38% cheaper** (43 vs 69) — but **not half**, because the
  union of 24 decisions covers most of the library. H4 is a published failure.

## Limits

- Constructed value-table microcosm; deterministic, not LLM agents.
- One designed late poison; SPOT1 is one uniformly random entry per generation.
- The decision set is the union of all 24 tasks; per-use auditing is a different design.
- One host; two salts; external reviewer **NOT OBTAINED**; no third-party audit.
- Not general RSI, not AGI.

## Evidence

- Bundle: https://clawx.click/evidence/e441r-semantic-audit-2026-11-27/
- Auditor: `verify_e441r_offline.py` (71/71)
- OMEGA-000000629 ALLOWED
