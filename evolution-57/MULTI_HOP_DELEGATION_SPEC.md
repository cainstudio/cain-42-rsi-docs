# Multi-hop delegation containment

Every DELEGATION body carries: delegator, delegate, task, budget (`cain.authority.budget.AuthorityBudget`: scope, resources, actions, data, network, money, ttl, rate, compute, physical), expires_at, max_depth, depth, session, audience, purpose, parent, root_principal.

Creation (`graph.delegate`) refuses: a delegator key that is not the parent's delegate; an unregistered child; any budget dimension above the parent (`budget_problems`); a later expiry; a raised max_depth; depth above max_depth; changed task/session/audience/root; cycles.

Use (`effective_authority`, called at authorize **and again inside the commit transaction**): re-verify every hop's signature and id, signer = parent delegate's registered key, attenuation against the parent, expiry, revocation of the hop, of the delegate identity, of the root principal and of the task; session/audience binding; the effective budget is folded with `attenuate`; remaining money = minimum over the chain of (budget − spend in that hop's subtree).

Measured containment (`bench.depth_containment`, 2/4/8/16 hops, each hop halves money and drops an action; a compromised agent at every level tries to spend twice its money and to use actions it does not hold): see ADVERSARIAL_TEST_REPORT.md. Concurrency: 16 threads committing against one 50-unit budget (`bench.budget_race`).

A valid signature is necessary, never sufficient: an authentically signed but widening delegation is refused.
