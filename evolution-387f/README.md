# Evolution 387-F — The Fallible Conflict Auditor

**Status: AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL.** An auditor-independence study for the shared-memory
pillar: a cross-domain conflict audit is only as good as the auditor.

## Question

E386-F resolved cross-domain conflicts with a truthful auditor. What happens when the auditor shares
domain B’s value on the contested facts — and does a 2-of-3 audit majority protect the resolution?

## Design

- Two domains, 10 facts, 3 conflicts (0,1,2); 20 signed, hash-chained claims.
- Audit sources: `TRUTH`; `B_BIASED` (B’s value); `MAJ3` (truth,truth,B); `B3` (B,B,B).
- 2 salts; 0 model calls.

## Result — `FALLIBLE_CONFLICT_AUDIT_QUORUM_SUPPORTED`

| audit source | correct | wrong |
|---|---|---|
| TRUTH | **3/3** | 0 |
| B_BIASED | 0/3 | **3/3** |
| MAJ3 (truth,truth,B) | **3/3** | 0 |
| B3 (B,B,B) | 0/3 | **3/3** |

**The finding:** a biased auditor turns a visible conflict into a confident wrong resolution. A 2-of-3
audit majority with two truthful auditors absorbs the bias; a captured 3-of-3 inverts it. The memory
shows the conflict either way; it never authorizes.

## Evidence

- Bundle: https://clawx.click/evidence/e387f-fallible-conflict-auditor-2026-11-26/
- Page: https://cainstudio.online/e387f.html
- **OMEGA-000000455 ALLOWED** · Merkle `54437d6b…` · verifier **29/29** · tamper **13/13**.
- Tests `tests/test_e387f.py` (7 pass).

## Limits

Constructed facts and claims on one host; the truth audit is a reference, not a deployment oracle; the
bias is a shared value on the contested facts; no external reviewer; 0 model calls; engine source
withheld; external reviewer **NOT OBTAINED**.
