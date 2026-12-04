# Witness protocol (cain52)

1. Enroll: operator, witness_id, public key, independence level with evidence.
2. Subscribe to checkpoints.
3. Verify schema, log signature, pinned key, monotonic size, consistency proof, staleness.
4. Reject rollback, same-size/different-root, invalid consistency, stale checkpoint.
5. Sign a receipt over `{witness_id, operator, level, log_id, tree_size, root_hex, checkpoint_timestamp, received_at}`.
6. Publish the receipt.

A receipt means "this witness accepted this commitment under this policy". It does not mean the
event is true. Witness quorum is not PBFT consensus quorum.
