# Hierarchical policy

Scopes: org, fleet, agent (bu/project are accepted by the API and can be layered). Precedence is
agent > fleet > org. Merge is stricter-wins: `allow` is intersected, `deny` and `mandatory_deny` are
unioned, `max_amount` is minimised. A policy version must increase; a stale version is refused.

`mandatory_deny` at org level cannot be weakened by a fleet policy. Ambiguous/unreadable policy
fails closed.
