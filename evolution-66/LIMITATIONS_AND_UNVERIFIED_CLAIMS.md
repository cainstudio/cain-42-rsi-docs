# Limitations and Unverified Claims — Evolution 66

If a statement is not supported by code and an executed result in `artifacts/e66/`, it is not claimed.

## E65 items and E66 status

| E65 gap | E66 |
|---|---|
| No per-child operation authorization | **resolved**: signed grants + per-op checks |
| No hierarchical mission graph | **resolved**: graph, critical path, invalidation |
| No independent high-risk verifier | **resolved**: tiers + independent verification |
| No supervisor daemon | **resolved**: detect/propose; disabled; external authorizer |
| Real provider BLOCKED | **architecture implemented**, real execution still **BLOCKED** |
| E62 E2E identity PARTIAL | **still PARTIAL** |
| Off-host anchor BLOCKED | **still BLOCKED** |
| Actual long soaks BLOCKED | **still BLOCKED** |
| ClawX basic page | **command center implemented locally**, not deployed |
| Evidence v2 | **v3 implemented and verified** |

## Not implemented / not evidenced

- A real model provider response. No `OPENAI_API_KEY`, `ANTHROPIC_API_KEY` or reachable model endpoint.
- A real issuer registry, credential, delegation and revocation store exercised through the AOS runtime.
- Off-host evidence anchoring.
- Actual 1 h / 24 h / 72 h / 168 h operation.
- Parallel or process-isolated specialist execution.
- Remote-effect reconciliation.
- Real monetary accounting.
- Per-worker memory/credential isolation.
- Third-party audit or certification.
- Production deployment.

## Claims that must not be made

- "Real multi-model execution." Only the adapter and a local HTTP stub ran.
- "10,000 hours of operation." Virtual clock only.
- "24/72/168-hour soak passed." Not run.
- "Independently certified." No third party.
- "End-to-end identity enforcement." Structural only.
- "Off-host anchored." Local directory only.
- "Production ClawX." Not deployed; tokens unset.
- "All 75 products integrated." 74 adapters; 11 exercised.
- "Collusion is detected with certainty." Structural evidence only.
- "Autonomous high-risk approval." A named human is required.
- "Workers are isolated processes." They are objects in one process.

## Environment

Python 3.14.4, SQLite stdlib, cryptography 50.0.2, Z3 5.1.0, bubblewrap available (E64), no provider
credentials, one reachable replica host with free disk.

## Residual risks

Shared tokens, local manifest trust, `adopt` trust, in-process workers, no remote reconciliation, no production
identity, no real provider, no off-host anchor, no long soak.
