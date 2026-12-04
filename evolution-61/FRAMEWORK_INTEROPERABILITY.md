# E61 Framework Interoperability

| Framework | Supported version | Identity acquisition | Test coverage | Status |
|---|---|---|---|---|
| Custom CAIN SDK / this package | E61 source in this repo | caller supplies `IdentityBundle` | 35 E61 tests + quickstart | IMPLEMENTED_AND_TESTED |
| MCP tool call boundary | local `MCPIdentityGate` | bundle + witness | `test_e61_commit_binding.py` | IMPLEMENTED_AND_TESTED |
| LangGraph | not pinned | would require an adapter to attach a bundle | none | NOT_IMPLEMENTED |
| CrewAI | not pinned | none | none | NOT_IMPLEMENTED |
| AutoGen | not pinned | none | none | NOT_IMPLEMENTED |
| OpenAI agent environments | none | none | none | NOT_IMPLEMENTED |
| Anthropic agent environments | none | none | none | NOT_IMPLEMENTED |
| Google agent environments | none | none | none | NOT_IMPLEMENTED |
| A2A agents | A2A spec; version NOT_REVERIFIED | none | none | NOT_IMPLEMENTED |
| OpenClaw | repo has OpenClaw components | not exercised by E61 | none | NOT_IMPLEMENTED |

Do not claim framework support because a framework can make HTTP requests. An adapter must acquire and
verify a credential, bind the runtime, propagate delegation, and enforce revocation. E61 has two real
executable demonstrations: the custom bundle + gate, and the local mTLS probe. Everything else is
unimplemented.
