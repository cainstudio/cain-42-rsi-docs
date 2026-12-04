# Open Agent Ecosystem

## Stable contracts in this evolution

| Contract | Entry point | Shape |
|---|---|---|
| Mission API | `MissionControlKernel.create/transition/checkpoint/cancel/resume` | Python object API |
| Agent API | `SwarmRuntime.delegate/submit_result/revoke` | Python object API |
| Capability API | `CapabilityRegistry` + `CapabilityManifest` | JSON-serialisable |
| Memory API | `MemoryFabric.write/query/search/consolidate/export` | Python object API |
| Delegation API | `AuthorityEnvelope`, `attenuation_ok` | JSON-serialisable |
| Execution API | `GovernedRuntime.execute`, `CapabilityRunner` | Python object API |
| Recovery API | `RecoveryEngine.diagnose` | Python object API |
| Evidence API | `cain.aos.verify.export_bundle` | file bundle |
| Verification API | `scripts/evolution63/verify_e63_offline.py` | CLI, exit code |

No HTTP server is added by E63. There is no hosted AOS endpoint. These are library contracts, not network APIs.
A network surface would need authentication, rate limits and the E62 boundary; it is Evolution 64 work.

## Interoperability status

| Ecosystem | Status |
|---|---|
| MCP | E62 has the enforcement boundary (`cain/mcp_proxy.py`, `cain/enforcement_fabric/`); AOS does not call it by default |
| A2A | `cain/a2a` exists; AOS does not use it |
| OpenAI / Anthropic agent SDKs | not integrated |
| LangGraph / CrewAI / AutoGen | not integrated |
| Temporal / Restate / DBOS | not integrated |
| SPIFFE/SPIRE | E62 lab exists; AOS does not obtain an SVID |
| OIDC/OAuth | E62 lab exists; AOS does not validate a token |
| Vector/graph DBs | not used; memory is SQLite + lexical search |

The honest summary: **AOS is a local library with clean Python contracts.** It is not interoperable with those
ecosystems yet. The table above is the gap list.

## Licensing and dependency compatibility

AOS uses only the Python standard library and, for the engines it calls, the repository's existing dependencies.
`cryptography` is used by the engines (Ed25519) and is already a repository dependency. No new dependency was added.
The repository `LICENSE` governs; basic local enforcement does not require a paid CAIN Studio subscription.

## Quickstart for a developer

```python
from cain.aos import MissionControlKernel, MissionContract, MissionJournal, MissionState
from cain.aos.capabilities import CapabilityRegistry
from cain.aos.composition import CompositionEngine
from cain.aos.governance import MissionAuthority
from cain.aos.memory import MemoryFabric
from cain.aos.runtime import GovernedRuntime

journal = MissionJournal("/tmp/aos/journal.db")
kernel = MissionControlKernel(journal)
contract = MissionContract(
    mission_id="msn-1", principal="human:you", organization="org:local",
    agent_identity="agent:demo", objective="review a coding action record",
    success_criteria=["record reviewed"], capability_allowlist=["CAIN-A75-024"],
    resource_budget={"tool_calls": 5, "wall_time_s": 60})
kernel.create(contract)
for s in ("UNDERSTANDING","PLANNING","PLAN_REVIEW","CAPABILITY_SELECTION",
          "CAPABILITY_ACTIVATION","READY"):
    kernel.transition("msn-1", s)

registry = CapabilityRegistry.from_agentic75()
plan = CompositionEngine(registry).compose(mission_id="msn-1", contract=contract.to_dict(),
                                           workflow=[{"sku":"CAIN-A75-024","step_id":"s1"}])
runtime = GovernedRuntime(kernel=kernel, authority=MissionAuthority(), registry=registry,
                          memory=MemoryFabric("/tmp/aos/mem.db", tenant="org:local"),
                          workspace="/tmp/aos/ws")
print(runtime.execute("msn-1", plan))
```

## What an external integrator should not assume

- That a capability's verdict is correct.
- That the journal is immutable.
- That AOS enforces identity; wire E62 for that.
- That memory is encrypted or semantically searchable.
- That missions survive a host failure; they survive a process restart with the same files.
