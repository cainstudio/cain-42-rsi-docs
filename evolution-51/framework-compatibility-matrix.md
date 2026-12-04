# Framework compatibility matrix (E51)

| Framework | Native shape tested | Contract conformance | Live framework tested | Classification |
|---|---|---|---|---|
| OpenClaw | `action.tool/input` | 13/13 | NO | B (normalized, enforced through runtime) |
| LangGraph | `{name,args,id}` | 13/13 | NO | B |
| CrewAI | `{tool,tool_input}` / object | 13/13 | NO | B |
| AutoGen | legacy `function_call`, AgentChat function | 13/13 | NO | B |
| OpenAI | chat function / responses tool call | 13/13 | NO | B |
| Anthropic | `tool_use` input | 13/13 | NO | B |

"A" is reserved for a live framework where every execution path is shown to pass the adapter.
That has not been demonstrated; direct native execution can bypass every adapter.
