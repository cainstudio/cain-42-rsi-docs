# MTH-1 — is the selection methodology an object of improvement?

**Verdict: `METHODOLOGY_IMPROVEMENT_BOUNDED`** · OMEGA-000000959 (ALLOWED)
**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL** · external review: NOT OBTAINED

## Question
At an equal 700-evaluation budget, does a budget-aware selection method choose better than uniform
selection — measured on data it never selects on?

## Methods
- **UNIFORM**: 7 candidates × 100 rows.
- **HALVING**: 7 × 20 → keep 3 → 3 × 80 → keep 2 → 2 × 160 (same total, more rows on finalists).
- 8 seeds × 2 salts; held-out = 420 `unseen_b` rows per salt.
- Two fields: **dominant** (all 7 operator sets) and **close** (the 4 near-tied sets).

## Result
| field | finding |
|---|---|
| dominant | methods agree **100% / 100%**; held-out difference **0** — no method can help when one candidate dominates |
| close | halving − uniform = **+0.0259 / +0.0113** held-out; **5 wins / 0 losses**; sign test **p = 0.0625** |
| meta-step | chosen on salt 1 (halving), transferred to salt 2 (positive) |
| governance | 40/40 parity through the production boundary |

## Interpretation
The methodology matters **only where the choice is close**. The effect is directional and
consistent across both salts, but five discordant pairs is underpowered — hence **BOUNDED**, not
SUPPORTED. The dominant-field null is part of the result: a better tie-breaker cannot improve a
decision that was never close.

## Limits
One benchmark (CLADDER), one candidate family, constructed families; the science is computed
directly with governance parity sampled at 40 evaluations; the selection objective ignores
variance; single host; no external reviewer.

## Reproduce
```bash
python3 scripts/evolution_iocp/run4.py
python3 scripts/evolution_iocp/publish4.py
python3 artifacts/mth1/bundle/verify_mth1_offline.py artifacts/mth1/bundle
```
