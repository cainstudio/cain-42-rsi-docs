# Evolution 78 — Research and Architecture Review

**Entity:** FIRME AI CORPORATION  
**Branch:** `evolution-78`  
**E77 acceptance baseline:** `492daa1dceaa57cacef6bf7e5f7eb3718ca66bc3`

## Evaluated sources and decisions

| Source | Idea | E78 decision |
|---|---|---|
| Temporal durable execution (docs.temporal.io) | event history, replay, activity retry, polling workers | E77's durable engine already implements the core; E78 adds a real remote worker and checkpoint replication instead of importing Temporal. |
| Kubernetes Agent Sandbox (kubernetes-sigs/agent-sandbox) | stable sandbox identity, lifecycle, warm pools, runtime delegation | Interfaces are documented. No cluster exists here, so K8s remains **BLOCKED**; bubblewrap remains the exercised local boundary. |
| MemoryCraft (daven3/MemoryCraft) | unified LoCoMo, LongMemEval, MemoryAgentBench, AMA-Bench, MemBench schema | Real LoCoMo evidence retrieval is measured. LongMemEval is loaded but labelled **NOT EVALUABLE** because its evidence labels cover all sessions. AMA/MemoryAgent/MemBench are schema-validated only. |
| OWASP Agentic Top 10 2026 | identity, tool misuse, memory poisoning, agent coordination risk | 10-level kill switch, signed organization identities, memory quarantine and tenant isolation. |
| NIST AI RMF 1.0 | govern/map/measure/manage | Measured claims, explicit limitations, release gate. No certification claimed. |
| LangGraph / CrewAI / Microsoft Agent Framework / OpenAI Agents SDK | orchestration ergonomics | Architectural comparison only; no framework was imported. CAIN keeps cryptographic authority and evidence in its own layer. |
| HN/Reddit production discussions | coordination overhead, retries, observability, cost | Smallest-sufficient teams, bounded delegation, throughput measured rather than agent count claimed. |

## Position

E78 adds organizations, research and measured improvement around E77's durable execution core.
It does **not** claim general intelligence, autonomous scientific discovery, production deployment,
third-party audit or thousands of concurrently executing agents.

## References
- https://docs.temporal.io/evaluate/understanding-temporal
- https://github.com/kubernetes-sigs/agent-sandbox
- https://huggingface.co/datasets/daven3/MemoryCraft
- https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/
