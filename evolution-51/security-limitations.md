# E51 security limitations

- Frameworks are **not installed**; adapters are tested against documented native shapes, not live
  runtime hooks. All six declare `live_framework_tested=false`.
- A native tool call can bypass every adapter. Enforcement requires routing or downstream tool
  protection (MCPGate or a resource-level policy).
- Session authentication is HMAC with a process secret; there is no hardware binding, mTLS, or OIDC.
- Approver identity is a string; there is no signature from the approver.
- Streaming and cancellation are declared unsupported rather than faked.
- Delegation is a simplified chain check, not a full authorization calculus.
- No third-party audit. Grades reflect that.
