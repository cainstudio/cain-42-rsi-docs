# Deployment guide

Local (no account):

```bash
pip install cryptography httpx pytest
python3 -c "from cain.governance.demo import run_demo; print(run_demo()['security_contract_identical'])"
python3 -m pytest tests/test_evolution51_adapters.py -q
```

In-process integration:

```python
from cain.governance.runtime import GovernanceRuntime
from cain.governance.adapters import ADAPTERS, make_identity, native_call

rt = GovernanceRuntime()
adapter = ADAPTERS["langgraph"](rt)
ident = make_identity(framework="langgraph", principal="agent-a", session="s-1")
token = rt.authenticator.issue("agent-a", "s-1")
out = adapter.govern(native_call("langgraph", "file.write",
                                 {"path": "/srv/app/x", "content": "ok"}), ident, token=token)
```

Production: replace `SyntheticWorld` with a real executor behind the same `apply` contract, keep
the capability/TTL/nonce checks, and put MCPGate in front of every tool. Do not expose the runtime
directly to agents.
