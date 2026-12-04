# Human approval

`require_approval` stores required count, distinct approver list and expiry. `approve` refuses
self-approval and duplicate approvers, and marks APPROVED only at threshold. Approvals are bound to
a request digest and expire. An approval for one action cannot authorize a different digest.
