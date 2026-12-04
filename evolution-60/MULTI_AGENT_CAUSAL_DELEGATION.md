# Multi-agent causal delegation

_Generated 2026-11-13T02:59:55Z from the implementation in this repository. Tests: `python3 -m pytest -q tests/test_evolution60_commit.py tests/test_evolution60_live.py tests/test_causal_authority_product.py tests/test_evolution57_causal.py` (run in `/root/e60-venv`, which has `psycopg`)._

E57 provides bounded delegation: actions, resources, money, expiry and depth attenuate at each hop; a child cannot
widen scope; a delegation is signed by the delegator; a parent revocation invalidates descendants. E60 adds the
downstream `impact()` view and the commit witness.

Tested: depth 2/4/8/16 containment, parent revocation, forged delegation, action signed by the wrong agent,
authority escalation, cross-tenant use. A parent still must satisfy its own final commit requirements; a child's
successful work is not permission.
