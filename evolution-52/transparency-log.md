# Transparency log

Append-only list of canonical records. Leaf = SHA256(0x00||canonical({seq,event})); node =
SHA256(0x01||left||right); empty root = SHA256(""). Signed tree head includes log_id, tree_size,
root_hex, timestamp, schema and an Ed25519 signature.

The log supports inclusion and consistency proofs. Publishing every event is not guaranteed by the
data structure; completeness is relative to the signed checkpoint.
