# Execution state machine

States: PROPOSED, AUTHENTICATING, AUTHORIZING, AWAITING_APPROVAL, AUTHORIZED, EXECUTING,
COMPLETED, DENIED, FAILED, CANCELLED, EXPIRED, REVOKED, UNKNOWN_OUTCOME.

Illegal transitions raise `ILLEGAL_STATE_TRANSITION`. Terminal states cannot be re-entered.

Important rule: an UNKNOWN_OUTCOME is never reported as DENIED. If execution fails after the
capability is consumed, the caller must not retry with the same capability; a new request is
required and the operator must reconcile the unknown result.
