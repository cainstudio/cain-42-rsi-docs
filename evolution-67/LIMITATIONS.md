# Limitations — E67

## Not implemented

- Real model provider calls (no credentials/endpoint).
- Real E62 issuer registry end-to-end.
- Off-host evidence anchoring.
- 250+ real workers (memory), 2,000/5,000 load tests.
- Actual 1/24/72/168-hour runs.
- Cross-host workers or network transport (pipes only).
- Per-worker OS user/cgroup/seccomp.
- Operator control buttons in ClawX.
- SSE/WebSocket streaming (polling only).
- Automatic task reassignment loop (caller/supervisor).
- Remote-effect reconciliation.
- Real monetary accounting.
- Model-driven specialist reasoning.
- Third-party audit.

## Do not claim

- "Thousand-agent fleet." Maximum real: 100 processes.
- "Real AI workers." The workers execute deterministic operations; no model was called.
- "10,000 hours of operation." Virtual clock.
- "24/72/168-hour soak." Not run.
- "Real provider integration." Adapters only.
- "End-to-end identity." Structural only.
- "Off-host anchored." Local only.
- "Production-ready." Not deployed.

## Weak points

1. Process-mode workers share UID/filesystem with the parent.
2. 100 workers consume ~10.6 GB; the bound is memory-critical.
3. Worker protocol has no framing recovery beyond JSON lines.
4. Grant signature excludes the mutable op counter.
5. `adopt` cannot prove the old worker is dead.
6. Evidence verifier trusts the manifest locally.
7. ClawX uses shared tokens, not per-user accounts.
8. No global fleet quota across parents.
