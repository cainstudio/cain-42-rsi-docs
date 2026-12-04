# E60 forensic baseline

_Generated 2026-11-13T02:59:55Z from the implementation in this repository. Tests: `python3 -m pytest -q tests/test_evolution60_commit.py tests/test_evolution60_live.py tests/test_causal_authority_product.py tests/test_evolution57_causal.py` (run in `/root/e60-venv`, which has `psycopg`)._

| capability | source | status | evidence |
|---|---|---|---|
| MCPGate JSON-RPC proxy, capability tokens, replay store | `cain/mcp_proxy.py` | IMPLEMENTED_AND_TESTED (self-hosted path) | existing proxy tests |
| Hosted `/mcp` tools/call path | `platform-gateway/main.py` + `cain/hosted_commit_gate.py` | PARTIAL: `call_service` now passes the MCPGate interceptor + E8 single-use commit; other hosted tools remain restriction-only | `/api/v1/mcpgate/hosted-gate/status`, live DENY on unauthenticated `call_service` |
| Causal authority graph, delegation, commit-time checks | `cain/causal_authority/` (E57) | IMPLEMENTED_AND_TESTED | `tests/test_evolution57_causal.py` (21) |
| Downstream impact after revocation | `CausalGraph.impact` | IMPLEMENTED_AND_TESTED | `tests/test_causal_authority_product.py` |
| Authority Witness | `cain/causal_authority/witness.py` | IMPLEMENTED_AND_TESTED | `tests/test_evolution60_commit.py` |
| Typed commit-time engine | `witness.evaluate` | IMPLEMENTED_AND_TESTED | 14 tests |
| SQLite durable adapter | `commit_adapters.SQLiteCommitAdapter` | IMPLEMENTED_AND_TESTED | commit + revocation + 8-way race |
| PostgreSQL durable adapter | `commit_adapters.PostgresCommitAdapter` | IMPLEMENTED_AND_TESTED against PostgreSQL 16.15 on `127.0.0.1:55432` | commit, replay, revocation, 4-way race |
| Local Git commit adapter | `commit_adapters.GitCommitAdapter` | IMPLEMENTED_AND_TESTED (local repo only; no push) | parent-change refusal test |
| Temporal / Restate / DBOS | none | BLOCKED: none installed, no workflow engine integration | see DURABLE_EXECUTION_INTEGRATIONS |
| Browser/payment commit adapter | none | BLOCKED: no controlled browser/payment sandbox in this environment | see BROWSER_AND_CODING_AGENT_GOVERNANCE |
| Physical AI / hardware-in-the-loop | E59 lab only | SIMULATED / BLOCKED for hardware | `docs/evolution-59/LIMITATIONS_AND_BLOCKERS.md` |
| Independent external validation | none | NOT_IMPLEMENTED | no third party ran these tests |
