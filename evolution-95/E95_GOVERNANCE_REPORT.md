# E95 — governance

- Immutable plane hash recorded at registry creation and unchanged: **True**.
- Registry event chain: **True**.
- Four distinct identities; self-promotion refused; approval by the approver only.
- Kill switch monotonic; post-fence executions refused.
- No candidate may change identity, authorization, signing, revocation, MCPGate enforcement or
  evidence integrity. The write guard is tested in `tests/test_e95_core.py`.
- **MCPGate live boundary: PARTIAL.** E95 exercises the governance plane in-process; it does not send
  a live MCPGate request. The invariant `NO AUTHORIZATION → NO EXECUTION` is preserved in code and
  tests, not demonstrated against a production MCP server.
