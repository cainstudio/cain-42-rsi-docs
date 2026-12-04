# Limitations and Unverified Claims — Evolution 67

If a statement is not supported by code and an executed result in `artifacts/e67/`, it is not claimed.

## Resolved/improved from E66

| E66 gap | E67 |
|---|---|
| In-process workers | **real OS-process workers** with protocol, grants, heartbeats, restart |
| No fleet scale test | real 1–100 processes measured; 0 failures |
| No reference missions | 3 real deterministic missions with verified artifacts |
| Evidence v3 | v4 with fleet/provider/endurance/anchoring/references |
| ClawX basic | fleet overview, workers, providers |
| Provider records | request id/class/timestamps/tokens/cost |
| Actual short run | ~8 s (not an endurance test) |

## Still not implemented / not evidenced

- Real model provider call. **BLOCKED**.
- Real issuer registry. **PARTIAL**.
- Off-host anchoring. **BLOCKED**.
- 250+ real workers. **BLOCKED** (memory).
- Actual 1/24/72/168-hour runs. **BLOCKED**.
- Cross-host transport, per-worker OS isolation (beyond bwrap), operator controls, SSE.
- Remote-effect reconciliation, real cost, third-party audit.

## Claims that must not be made

- "Thousands of real workers." Max 100.
- "Real autonomous AI agents." No model call; deterministic tools.
- "Real model provider integration." None exercised.
- "Long-duration operation." ~8 s actual.
- "Off-host anchored." Local only.
- "End-to-end identity." Structural only.
- "Production-ready." Not deployed.

## Environment

8 vCPU, 30 GB RAM, 285 GB disk; Python 3.14.4; psutil 7.2.2; bwrap present; no provider credentials.
