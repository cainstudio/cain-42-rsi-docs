# Distributed control plane

Classified operations:
- strong consistency: revocation, policy version, approval state (single writer today);
- transactional: enrollment, fleet membership;
- eventual: audit export, metrics.

There is no multi-region control plane. SQLite is a single writer. A regional failure takes the
control plane down; enforcement already issued capabilities continue until expiry. This is
documented, not solved.
