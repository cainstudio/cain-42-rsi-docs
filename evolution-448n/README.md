# E448-N — A live decision is not idempotent

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

Every audit study in this line assumed a record can be checked by re-running the action. For a live,
side-effecting decision that is false: a second call is a **new** decision.

| check | result |
|---|---|
| re-executions with a different decision id | **6/6** |
| receipts VALID on two independent checks | **6/6** |
| tampered seals rejected | **6/6** |
| seals reporting `authorizes=false` | **6/6** |
| verdict changes observed | 0 |

**A re-run cannot validate a past decision — it makes a new one.** Verify the receipt.

Verdict: **RECEIPT_NOT_REEXECUTION_SUPPORTED** (H1–H5; H6 external review blocked).
Evidence: https://clawx.click/evidence/e448n-receipt-not-reexecution-2026-11-27/ (OMEGA-000000677).
