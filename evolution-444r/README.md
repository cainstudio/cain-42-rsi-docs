# E444-R — Batch audit dominates per-decision audit

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL.**

## Question

E441-R failed its "decision audit is under half" hypothesis. Is it cheaper to re-derive the whole
library once per generation, audit the decision set, or verify the inputs of every decision?

## Design

- 69-entry library with one late poison and four descendants.
- Three post-injection generations, 24 affected tasks each (72 uses).
- Strategies: `NONE`, `DECISION` (batch over the union of task inputs), `FULL` (whole library),
  `PER_USE` (verify each task's inputs before use).
- Two committed salts; deterministic; 0 model calls.

## Result

**Verdict: `BATCH_AUDIT_DOMINATES_PER_USE`.**

| strategy | audit cost | exposed uses | final affected |
|---|---|---|---|
| NONE | 0 | 72 | 0% |
| DECISION | **120** | 0 | 100% |
| FULL | **207** | 0 | 100% |
| PER_USE | **243** | 0 | 100% |

All three checking strategies are exact. The cost order **DECISION < FULL < PER_USE** holds on both
salts. Verifying each decision costs its fan-in over 72 uses (243), more than re-deriving the
69-entry library once per generation (207).

**The rule:** when one batch is smaller than the total fan-in of the actions, audit the batch.

## Limits

- Constructed value-table microcosm; deterministic, not LLM agents.
- Cost is entry re-derivations only; latency, money and I/O are not modelled.
- One designed late poison; no change after repair; one host; two salts.
- External reviewer **NOT OBTAINED**; no third-party audit; not general RSI, not AGI.

## Evidence

- Bundle: https://clawx.click/evidence/e444r-batch-audit-2026-11-27/
- Auditor: `verify_e444r_offline.py` (50/50)
- OMEGA-000000635 ALLOWED
