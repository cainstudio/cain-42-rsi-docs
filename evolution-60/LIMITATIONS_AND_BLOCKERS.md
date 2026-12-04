# Limitations and blockers

_Generated 2026-11-13T02:59:55Z from the implementation in this repository. Tests: `python3 -m pytest -q tests/test_evolution60_commit.py tests/test_evolution60_live.py tests/test_causal_authority_product.py tests/test_evolution57_causal.py` (run in `/root/e60-venv`, which has `psycopg`)._

- **No hardware**: no TPM/TEE/HSM, no robot, drone, PLC, camera or actuator. E59 physical work is simulation/SITL.
- **No independent validation**: every test here was run by the development environment; no third party reproduced it.
- **No independent failure domain**: four Vultr replicas, one administrative account.
- **Hosted `/mcp`**: restriction-only guards; customer tool calls are not proven to pass the full MCPGate gate.
- **Self-hosted appliance**: not a public download yet; the package exists but is not published.
- **Durable workflows**: Temporal/Restate/DBOS absent; no adapter.
- **Browser/payment**: no controlled sandbox; no adapter.
- **PostgreSQL**: tested on a local test container; connection per commit, no pooling; no failover.
- **Evidence**: signed receipt proves one transactional store; external effects and measurement truth are not proven.
- **HF Space**: not updated for E60.
