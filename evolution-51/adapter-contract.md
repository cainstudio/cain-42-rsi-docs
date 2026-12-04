# Adapter contract

All adapters implement: `capabilities()`, `normalize(raw, identity)`, `establish_session`,
`request_authorization`, `request_human_approval`, `execute_governed_action`, `revoke_authority`,
`health_check`, `govern` (full path).

`AdapterCapabilities` declares every capability. `live_framework_tested` is `false` for all six
adapters in this environment because the frameworks themselves are not installed.

Known bypass paths are declared per adapter and included in `health_check()`. An adapter is not a
boundary; MCPGate or the downstream tool is.
