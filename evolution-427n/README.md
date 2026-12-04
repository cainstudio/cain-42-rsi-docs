# E427-N — Byzantine retrieval: union, not majority

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

The index is the mechanism (E424-N). Here the index lies. Three replicas serve 16-record buckets
over one governed memory; one or two may omit the correct record.

| policy | one liar | two liars |
|---|---|---|
| trust one replica | 0% | 0% |
| majority of three | 100% | 0% |
| union of three | 100% | **100%** |
| full scan | 100% | 100% (105.6 examined) |

Union examined **8.6** candidates under two liars. Completeness is a **set-union** property, not a
vote: two colluding replicas cannot remove what the third holds. Union does not restore truth about
which record is correct — it restores the candidate set, and the filter still decides.

Verdict: **BYZANTINE_INDEX_UNION_SUPPORTED** (H1–H5; H6 external review blocked).

Evidence: https://clawx.click/evidence/e427n-byzantine-index-2026-11-27/ (OMEGA-000000592 ALLOWED).
