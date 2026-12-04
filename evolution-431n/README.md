# E431-N — Independence is required per axis, not per replica

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

E427-N: completeness = union. E429-N: integrity = pinned hash. E431-N attacks both at once — an
index liar omits the correct id while a store liar forges its payload, and the honest index and honest
store are **different replicas**.

| policy | split | same |
|---|---|---|
| trust one index + one store | 0% | 0% |
| union alone | 0% | 0% |
| hash alone | 0% | 0% |
| **union + pinned hash** | **100%** | **100%** |
| full scan | 100% | 100% |

When every index omits: union + hash **0%**, full scan **100%** — no operator recreates a payload
nobody serves.

Verdict: **RETRIEVAL_PIPELINE_COMPOSITION_SUPPORTED** (H1–H5; H6 external review blocked).
Evidence: https://clawx.click/evidence/e431n-retrieval-pipeline-2026-11-27/ (OMEGA-000000606 ALLOWED).
