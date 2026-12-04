# E51 architecture

```
native tool call (LangGraph / CrewAI / AutoGen / OpenAI / Anthropic / OpenClaw)
      │  adapter.normalize -> GovernanceRequest (strict schema)
      ▼
identity: asserted vs HMAC-authenticated session
      ▼
policy check + delegation attenuation + risk classification
      ├─ HIGH/CRITICAL -> REQUIRE_APPROVAL (no capability)
      ▼
single-use capability bound to principal, tool, parameters, policy version, epoch
      ▼
execute: verify -> consume -> synthetic/real tool -> oracle snapshot diff
      ▼
ExecutionRecord + evidence digest
```

The adapter never executes directly. `GovernanceRuntime.execute` is the only path that calls the
world. The oracle from E50 measures the actual effect.
