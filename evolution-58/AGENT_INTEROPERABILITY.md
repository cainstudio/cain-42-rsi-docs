# Agent interoperability

E58 adds no new framework adapter. Agents reach the fabric through `Fabric.execute(raw_request, agent_key=...)`.
The E51 adapters (OpenClaw, LangGraph, CrewAI, AutoGen, OpenAI, Anthropic shapes) and E55's live LangGraph run
exercise the E51 runtime, **not** this fabric (G17 NOT_TESTED). Wiring an E51 adapter to emit
`cain58.execution-request.v1` is the next step.
