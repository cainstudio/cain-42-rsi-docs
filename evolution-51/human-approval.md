# Human approval

HIGH/CRITICAL actions return `REQUIRE_APPROVAL` and no capability. `approve()` creates a capability
bound to the exact request digest and an approval record with an approver identity, issue time,
expiry and single-use flag.

An approval for request A cannot execute request B: the decision carries `request_digest`, and
execution rejects a mismatch. Changing parameters creates a new digest and requires a new approval.

The approval record is consumed on first execution. A second execution with the same decision is
refused by both the approval flag and the capability nonce.
