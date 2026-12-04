# E439-R — Late poisoning: admission is not enough

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL.**

## Question

The poison arrives **after** the memory is already clean and trusted. How many wrong actions
happen before an audit detects it, and does rollback restore capability?

## Design

- Clean library: 36 verified two-op macros, 16 G1, 12 G2.
- One opaque import added after admission, plus four descendants.
- Three post-injection generations, 24 affected tasks each = 72 uses.
- Schedules: `NONE`, `EVERY`, `EVERY2`, `ON_FAILURE`.
- Two committed salts; deterministic; 0 model calls.

## Result

**Verdict: `POST_ADMISSION_AUDIT_AND_ROLLBACK_SUPPORTED`.**

| schedule | wrong uses | final affected | latency | false usable |
|---|---|---|---|---|
| NONE | 72 | 0% | — | 2 |
| EVERY | 0 | 100% | 0 | 0 |
| EVERY2 | 24 | 100% | 1 | 0 |
| ON_FAILURE | 1 | 100% | 0 | 0 |

Rollback restores the full final capability in every detected arm. The schedule sets the exposure:
a full audit every generation exposes none; every second generation exposes one generation; an
audit triggered by the first failure exposes one action.

## Limits

- Constructed value-table microcosm; deterministic, not LLM agents.
- One designed late poison; a descendant poisoned after the audit is not modelled.
- The audit is a full re-derivation; sampled audits and audit cost are not modelled.
- Exposure counts task evaluations, not real-world actions; one host; two salts.
- External reviewer **NOT OBTAINED**; no third-party audit; not general RSI, not AGI.

## Evidence

- Bundle: https://clawx.click/evidence/e439r-late-poison-2026-11-27/
- Auditor: `verify_e439r_offline.py` (59/59)
- OMEGA-000000624 ALLOWED
