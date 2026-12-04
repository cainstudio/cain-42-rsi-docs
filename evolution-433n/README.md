# E433-N — The cost frontier of Byzantine retrieval

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

For every cell of f index liars × g store liars, which policy is the cheapest that stays exact?

| f | g | cheapest exact |
|---|---|---|
| 0 | 0 | trust1 |
| >0 | 0 | union3 |
| 0 | >0 | hash3 |
| 1–2 | 1–2 | union_hash |
| 3 | <3 | full_scan |
| any | 3 | none (unrecoverable) |

- trust at (0,0): **10.1** work; union+hash at (1,1): **38.4** vs **141.4** for a full scan; (2,2) still 100%.
- Exactness matches the closed-form rule in all 80 policy-cells; replicated.

Verdict: **RETRIEVAL_COST_FRONTIER_SUPPORTED** (H1–H5; H6 external review blocked).
Two disclosed deviations: D1 corrected the work metric (ids scanned), D2 fixed an analysis ordering.
Evidence: https://clawx.click/evidence/e433n-cost-frontier-2026-11-27/ (OMEGA-000000610 ALLOWED).
