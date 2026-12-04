# Limitations

- Federation nodes are local processes; no independent operator exists.
- Trust/nonce state is durable locally (SQLite), but there is no shared multi-node replay store.
- The cross-language implementation covers verification (Node), not node operation; the governance node itself is Python.
- No cross-org load or 100k-identity benchmark.
- No legal license review.
- No third-party audit or certification.
- Evidence proves integrity/authenticity, not event truth.
