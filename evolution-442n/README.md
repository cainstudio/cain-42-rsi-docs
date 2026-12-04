# E442-N — A predictable audit is free to evade

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

E440-N showed inherited "already tried" records must be re-run. Here the insider sees **which**
records the defender will verify (16 cells, fraction p poisoned, m verified).

| p | m | deterministic | random |
|---|---|---|---|
| 0.5 | 0 | 50% | 50% |
| 0.5 | 8 | **50%** | **75%** |
| 0.5 | 16 | 100% | 100% |
| 1.0 | 8 | 50% | 50% |

A deterministic schedule is evaded at no cost (the insider poisons the unverified cells), so accuracy
is flat at 50% however many cells you check. Randomising reaches 75% at the same cost (+25 points).
When every cell is poisoned, both equal m/16 and only coverage matters.

Verdict: **RANDOMISED_AUDIT_SCHEDULING_SUPPORTED** (H1–H5; H6 external review blocked).
Evidence: https://clawx.click/evidence/e442n-audit-randomisation-2026-11-27/ (OMEGA-000000630).
