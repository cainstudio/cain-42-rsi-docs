# Research landscape

_Generated 2026-11-13T02:59:55Z from the implementation in this repository. Tests: `python3 -m pytest -q tests/test_evolution60_commit.py tests/test_evolution60_live.py tests/test_causal_authority_product.py tests/test_evolution57_causal.py` (run in `/root/e60-venv`, which has `psycopg`)._

Primary sources named in the E60 brief were **not re-fetched in this session**; no result from them is claimed.
Recorded status: `NOT_REVIEWED_IN_THIS_SESSION`.

| source | why it matters | status |
|---|---|---|
| Temporary Authority, Permanent Effects (arXiv 2607.10487, per brief) | commit-time authority witnesses | not reviewed here |
| Microsoft Agent Governance Toolkit | policy intervention points, hooks, agent OS | not reviewed here |
| MCP execution invariants (arXiv 2606.29073, per brief) | eight runtime invariants | not reviewed here |
| Temporal / Restate / DBOS | durable execution, retry/replay | not installed; blocked |
| OpenTelemetry / in-toto / Sigstore / SPIFFE / Cedar / OPA | evidence, identity, policy | existing CAIN integrations only; not re-assessed |

What was used: the repository's own E57 formal models (`cain/causal_authority/formal.py`), SQLite/PostgreSQL
transaction semantics, and the local PostgreSQL 16.15 container. This keeps G3 PARTIAL rather than passing it on
unread citations.
