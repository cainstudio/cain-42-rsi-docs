# Causal revocation

`graph.revoke(target, key, reason)`: allowed for the target's issuer or a pinned principal above it; writes a REVOCATION node and a `revoked` row in its own `BEGIN IMMEDIATE` transaction; returns the affected descendants by kind (delegations, actions, decisions, commits, effects, approvals). Revocation is permanent and its history is in `revoked` + REVOCATION nodes.

Enforcement: `effective_authority` treats a revoked delegation, delegate identity, root principal or task as no authority; it runs at authorize and inside every commit. Pending tokens of descendants therefore fail at commit. Approvals are revoked the same way. Key compromise of an agent = revoke its AGENT node (every chain through it dies). Organization trust withdrawal for federation is E55's `revoke_trust`; E57 does not yet join E55 federation trust into the causal graph.

Propagation to remote enforcement replicas is **SIMULATED** (`distributed.propagation_sim`): gossip with random delay, one disconnected replica, freshness bound `max_staleness_s` = 2 s. HIGH-risk checks on a stale replica are denied; LOW-risk allows on a stale replica require a declared availability exception and are recorded. The simulation also counts HIGH-risk allows that happen inside the propagation window — that window is the price of any cached replica and is reported, not hidden.

Tested: parent, intermediate and leaf revocation; agent identity revocation; revocation during execution (between authorize and commit); revocation inside an external-service window (compensation); replay of a revoked authorization.
