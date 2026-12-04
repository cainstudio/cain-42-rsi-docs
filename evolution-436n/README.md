# E436-N — Does the improvement survive the carrier?

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

Four generations each add 6 retrievable entries to one governed memory. Capability is the fraction
of 24 classes whose entry can still be retrieved and verified.

| arm | G0 | G1 | G2 | G3 |
|---|---|---|---|---|
| honest | 25% | 50% | 75% | 100% |
| trust one index+store | 12.5% | 25% | 37.5% | 50% |
| union+hash (1 liar/axis) | 25% | 50% | 75% | 100% |
| union+hash (2 liars/axis) | 25% | 50% | 75% | 100% |
| no memory | 0% | 0% | 0% | 0% |

Trusting a Byzantine carrier loses **50 points** of a **75-point** improvement. Union (completeness)
plus pinned hash (integrity) preserves the full curve. The carrier is part of the capability.

Verdict: **RSI_SURVIVES_BYZANTINE_CARRIER_SUPPORTED** (H1–H6; H7 external review blocked).
Evidence: https://clawx.click/evidence/e436n-rsi-byzantine-carrier-2026-11-27/ (OMEGA-000000613).
