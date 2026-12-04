# Enforcement gap analysis

_Generated 2026-11-13T02:59:55Z from the implementation in this repository. Tests: `python3 -m pytest -q tests/test_evolution60_commit.py tests/test_evolution60_live.py tests/test_causal_authority_product.py tests/test_evolution57_causal.py` (run in `/root/e60-venv`, which has `psycopg`)._

| gap | current state | consequence | next step |
|---|---|---|---|
| Hosted `/mcp` is not the full MCPGate decision/commit boundary | `call_service` is now gated; other hosted tools are restriction-only | the full hosted customer-call claim is still not made | extend the gate to the remaining state-changing tools, then prove ALLOW and DENY on the live path |
| Self-hosted appliance not a public download | package exists at `deploy/mcpgate-standalone` | buyers cannot inspect or run it | publish a checksummed archive and a download page |
| No independent validator failure domain | four Vultr hosts, one administrative account | quorum is vendor-operated; not independent | external validator/witness recruitment |
| No durable workflow integration | Temporal/Restate/DBOS absent | retries/resumes are not governed by CAIN | adapter against one real engine |
| No browser/payment commit adapter | no controlled browser/payment sandbox | browser claims remain design | sandbox adapter with exact form/amount binding |
| No hardware attestation | software keys only | physical permits refused (correct) | TPM/TEE evidence and an operator verifier |
| No third-party audit | same-project tests only | no independent validation | external assessment |
