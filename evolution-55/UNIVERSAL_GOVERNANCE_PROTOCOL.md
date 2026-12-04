# Universal governance protocol (interop view)

Reuses `cain.governance.v1` for agent actions and adds `CAIN55/CROSS-ORG-GRANT/v1`,
`CAIN55/TRUST-AGREEMENT/v1`, `CAIN55/REGISTRY-RECORD/v1`, `CAIN55/EVIDENCE-ENVELOPE/v1`.

Canonical JSON (sorted keys, no whitespace, ASCII), SHA-256 over `{domain, ...fields}`, Ed25519
signatures. Domain separation prevents replay across object types.
