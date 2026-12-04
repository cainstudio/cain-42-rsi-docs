# MTH-2 — erratum and corrected equal-budget comparison

**Verdict: `PARTIAL`** · OMEGA-000000963 (ALLOWED)
**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

## Erratum on MTH-1
MTH-1's close-field arms were **not** equal: uniform 4×100 = 400 evaluations, halving
4×20+2×80+2×160 = 700. Its dominant-field arms were equal (700/700). The close-field
"advantage" is therefore confounded by 75% more budget. The MTH-1 bundle is preserved unchanged;
its public claim is now `CONFOUNDED_BY_ERRATUM`.

## Corrected result (equal 700 per arm, ~uniform 4×175 vs halving 4×25→2×150→2×150)
| held-out family | alpha Δ | beta Δ | W/L |
|---|---|---|---|
| order | 0.0000 | −0.0435 | 2 / 4 |
| unseen_b | 0.0000 | +0.0128 | 1 / 2 |

At equal budget the method advantage **does not replicate** on a different paraphrase family
(sign p = 0.69) and is negative on one salt. Verdict PARTIAL; the claim is published as
`CORRECTED_NEGATIVE`.

## What does hold
A signed method artifact (`INHERITED_METHODOLOGY.json`, plan 4×25→2×150→2×150, budget 700) was
executed by a **separate OS process** and returned the same winner as the local run. Inheritance is
reproduction, not storage.

## Reproduce
```bash
python3 scripts/evolution_iocp/run5.py
python3 scripts/evolution_iocp/publish5.py
python3 artifacts/mth2/bundle/verify_mth2_offline.py artifacts/mth2/bundle
```
