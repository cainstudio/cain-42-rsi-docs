# Continuous policy assurance

Code: `cain/assurance/e56/policy.py`. Neutral format `cain56.policy.v1` (rules with effect, principals, actions, resource prefixes, priority, expiry, delegation bounds; highest priority wins, deny wins ties, default applies otherwise). Converters: `from_e50(Policy)`, `from_controlplane(effective_policy)`.

Static checks: unsafe default, missing version, duplicate IDs, excessive permission (`*`), missing expiration, expired rules, unbounded delegation, dangerous exception (higher-priority allow over a deny on admin/delete/transfer/shell/key actions), contradiction (allow/deny overlap at equal priority), unreachable (shadowed) rules.

Impact analysis (`impact(old, new, history)`): evaluates both versions over every principal/action/resource named in either version or in the decision history plus an "unlisted" sentinel; reports every changed decision, widened vs narrowed, affected principals/actions/resources, historical decisions that would differ, tests to re-run, and the change class (any widening ⇒ SECURITY).

Activation (`PolicyHistory.activate`): a widening needs an approval bound to the new policy's digest; a policy with a HIGH finding needs approval. Versions are hash-chained; every decision records the exact policy digest it used.

Optimization (`optimize_preserving_authority`): drops expired and shadowed rules, then refuses the result if any decision widens.

Limit: the universe is finite; a resource prefix not named anywhere is represented only by the sentinel.
