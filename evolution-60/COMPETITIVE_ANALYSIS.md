# Competitive analysis

_Generated 2026-11-13T02:59:55Z from the implementation in this repository. Tests: `python3 -m pytest -q tests/test_evolution60_commit.py tests/test_evolution60_live.py tests/test_causal_authority_product.py tests/test_evolution57_causal.py` (run in `/root/e60-venv`, which has `psycopg`)._

| system | what it does | relation to E60 | not claimed |
|---|---|---|---|
| Temporal / Restate / DBOS | durable workflow state, replay, retries | CAIN should govern activity authority around them, not replace them | no integration was run |
| Microsoft Agent Governance Toolkit | stateless policy at intervention points | CAIN differs by binding authority to a durable commit and an offline receipt | not benchmarked |
| MCPGate / self-hosted proxy | call-level enforcement | commit-time witness adds the durable-effect layer | hosted path gap remains |
| PostgreSQL / SQLite | transactions and row versions | E60 uses them as real commit boundaries | no universal cross-system atomicity |
No competitor was executed. No superiority claim is made.
