# MCPGate enforcement

The adapter is not the boundary. The enforced path is:

1. adapter normalizes the call;
2. runtime authorizes and mints a single-use capability;
3. execution verifies and consumes the capability;
4. only then the tool/effect is invoked;
5. the E50 oracle observes the state change.

Bypasses: a native framework tool call, a second client, or a raw API request that never enters the
adapter is **out of boundary**. E50 measures this explicitly (`DS-03`): it changes state and is
reported, never counted as a gate success.
