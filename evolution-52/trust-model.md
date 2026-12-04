# Trust model

Separate claims, never collapse them:

1. **Authenticity** — a pinned producer key signed these bytes.
2. **Integrity** — bytes and leaf hashes match.
3. **Inclusion** — the record is in the committed tree.
4. **Ordering** — sequence numbers are contiguous.
5. **Completeness** — the bundle holds every record in the committed tree (relative to the
   checkpoint; it does NOT prove the operator committed every event that happened).
6. **Consistency** — the new tree extends the previous one.
7. **Witness** — N distinct operators accepted this checkpoint under a policy.
8. **Independence** — measured by operator/administrative control, not key count.
9. **Event truth** — **not established** by any of the above.

The verification report reports each dimension separately.
