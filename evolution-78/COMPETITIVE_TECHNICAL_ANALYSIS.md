# Evolution 78 — Competitive Technical Analysis

| Capability | Temporal | LangGraph/CrewAI/OpenAI Agents SDK | Kubernetes Agent Sandbox | CAIN E78 |
|---|---|---|---|---|
| Durable execution | Strong, mature | Framework-dependent | Not its focus | Local durable engine + SIGKILL recovery |
| Cross-host execution | Strong | Framework-dependent | Pod orchestration | One real remote task + checkpoint replica |
| Cryptographic authority attenuation | Not native | Not native | Runtime isolation, not CAIN grants | Ed25519 grants, 10-level halt |
| Independent re-execution | Not its focus | Usually LLM judge/self-check | Not its focus | Deterministic engine re-execution |
| Research loop | Durable workflows can host it | Agent graphs can host it | Runtime only | Real local experiment loop |
| Public memory benchmarks | N/A | N/A | N/A | LoCoMo scored; LongMemEval not evaluable |
| Production maturity | High | High | Emerging | Development-grade only |

CAIN's differentiator is not raw orchestration. It is the combination of attenuated authority,
independent verification and evidence. E78 does not claim feature superiority over these systems;
it claims a different governance boundary and much smaller operational evidence base.
