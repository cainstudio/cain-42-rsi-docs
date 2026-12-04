# Delegated authority

Delegations bind delegator, delegate, actions, max amount, expiry, depth and parent. Attenuation is
enforced: actions ⊆ parent, amount ≤ parent, expiry ≤ parent, depth ≤ 3, no self/cycle. Revoked and
expired delegations are refused. A child capability cannot be used for an action or amount outside
the grant.
