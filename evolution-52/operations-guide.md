# Operations

Metrics that matter: checkpoint age, sequence gaps, witness agreement, invalid signatures,
consistency failures, revoked keys, open disputes, verification latency. Availability is not trust:
an online witness can be malicious; an offline witness's prior receipts remain valid.

Runbook: on invalid signature → stop ingestion, preserve bytes, open a dispute. On split view →
compare witnessed checkpoints, publish both, never overwrite. On key compromise → add to
`revoked_keys`, rotate, re-verify.
