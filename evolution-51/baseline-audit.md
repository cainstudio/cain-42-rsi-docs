# E51 baseline audit — framework integrations

Inspected before writing any adapter. Existing integration code:

| Path | What it is | Intercepts before execution | Mandatory authorization | Evidence |
|---|---|---|---|---|
| `cain/adapters/langchain.py` | LangChain callback handler | observe-only | no | none |
| `cain/adapters/crewai.py` | CrewAI guard wrapper | wraps registered tools | opt-in | no |
| `cain/adapters/llamaindex.py` | LlamaIndex wrapper | wraps registered tools | opt-in | no |
| `cain/mcp_proxy.py` | MCPGate boundary | yes | opt-in (env) | yes |
| `cain/continuum/hosted_capability.py` | hosted capability gate | yes | when issuer configured | decision ledger |
| OpenAI / Anthropic / AutoGen / LangGraph / OpenClaw | **no governed adapter existed** | — | — | — |

Classification before E51: `langchain` C (observability), `crewai`/`llamaindex` B (wrapping, opt-in),
MCPGate A for MCP-shaped calls, everything else E (unsupported).

The missing piece was a framework-independent request representation and one runtime that all
adapters call. E51 adds it; it does not claim live framework execution (frameworks are not installed
in this environment).
