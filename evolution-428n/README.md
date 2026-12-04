# E428-N — Verified retrieval: completeness + integrity

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

E427-N's union restores a missing row. E428-N attacks the row: a lying index serves the correct id
with a forged payload that keeps the filter prefix and flips the answer nibble.

| policy | honest | 1 liar | 3 liars |
|---|---|---|---|
| trust one replica | 100% | 0% | 0% |
| audit against signed store | 100% | 100% | 100% |
| union, no audit | 100% | 0% | 0% |
| union + audit | 100% | 100% | 100% |
| full scan + audit | 100% | 100% | 100% (108.8 examined) |

Union + audit examined **9.3** candidates. Completeness and integrity are different operators:
union restores the candidate set, the signed record restores the truth of a row.

Verdict: **RETRIEVAL_INTEGRITY_AUDIT_SUPPORTED** (H1–H5; H6 external review blocked).
Evidence: https://clawx.click/evidence/e428n-verified-retrieval-2026-11-27/ (OMEGA-000000598 ALLOWED).
