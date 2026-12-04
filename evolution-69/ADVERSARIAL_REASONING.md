# Adversarial Collective Reasoning

Roles: producer, verifier (different identity and field), challenger (independent method), auditor (claim/evidence
consistency), aggregator. `AdversarialVerifier` returns ACCEPT only with explicit independent evidence; REJECT on a
counterexample or audit failure; ESCALATE on insufficient independence or unresolved disagreement.

Majority voting is never used. Three agents agreeing on the same weak claim is still a weak claim.

## Measured

- Same-field verifier → ESCALATE.
- Producer as auditor → ESCALATE.
- Counterexample → REJECT.
- Challenger disagreement → ESCALATE, not ACCEPT.
- 60-case suite: E68 correlated recompute accepted 40 wrong cases; E69 accepted 0 wrong cases.
