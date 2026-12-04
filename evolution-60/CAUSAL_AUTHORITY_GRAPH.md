# Causal Authority Graph

_Generated 2026-11-13T02:59:55Z from the implementation in this repository. Tests: `python3 -m pytest -q tests/test_evolution60_commit.py tests/test_evolution60_live.py tests/test_causal_authority_product.py tests/test_evolution57_causal.py` (run in `/root/e60-venv`, which has `psycopg`)._

Nodes are typed: PRINCIPAL, AGENT, TASK, DELEGATION, ACTION, APPROVAL, DECISION, COMMIT, EFFECT, OBSERVATION,
REVOCATION. Each has a hash-addressed id, parents, issuer, signature and time. Edges are parent references.

Authority is **not** inferred from connectivity: it is computed from explicit grants and bounded delegation
(`effective_authority`), with monotonic attenuation of actions, resources, money, expiry and depth. An artifact's
provenance is not permission to use it; a data edge does not create authority.

`CausalGraph.impact(target)` returns every descendant, and for each ACTION whether it is COMMITTED, PREPARED or
PENDING, with the causal path and any committed effects. Revocation cannot undo an effect; it refuses commits that
have not happened.

Live product: `POST /api/v1/causal-authority/scenario` runs one of eight domains, revokes an upstream delegation,
returns the affected operations and the refusal, then establishes fresh authority and commits.
