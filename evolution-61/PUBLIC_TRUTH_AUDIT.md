# E61 Public Truth Audit

## Scope

Reviewed the public surfaces for E61-specific claims: `cainstudio.online`, `mcpgate.online`,
`clawx.click`, `audit.cainstudio.online`, and the Hugging Face Space. E61 was not advertised before this
work; no E61 claim was added to the main marketing pages.

## Findings

| Claim area | Finding | Action |
|---|---|---|
| "Universal federation" | Not demonstrated; only a local two-org simulation | Not advertised |
| "Real-time global revocation" | Not measured; local registry only | Not advertised |
| "Hardware-attested identity" | No TEE/hardware quote | Not advertised |
| "SPIFFE/SPIRE integration" | SPIRE not installed; validators are real | Described as BLOCKED in E61 docs |
| "Third-party certification" | None | Not claimed |
| CAIN-45 references | Some legacy pages may still say CAIN-45 | NOT_FIXED in this pass; flagged |
| Product responsibilities | CAIN Studio = hosted governance; MCPGate = execution enforcement; ClawX = agent-facing; Audit Center = evidence inspection | E61 docs use this framing |

## Required corrections before any public E61 page

- Say "local two-organization simulation", not "universal federation".
- Say "fail-closed local revocation", not "global real-time revocation".
- Say "software-issued and validated credentials", not "hardware-attested identity".
- Say "SPIRE adapter BLOCKED; JWT/X.509 validators tested", not "SPIRE integrated".
- Say "offline verifier", not "independently certified".

No public E61 claim should exceed `LIMITATIONS_AND_UNVERIFIED_CLAIMS.md`.
