# Performance

Federation tests are functional, not load tests. Measured local numbers from E53 remain the only
load data: 230.6 authorize+execute/s, 10k inventory 0.123 s. Cross-org latency and 100k identity
tests were **not** run; no number is claimed.

## E55 measured (2026-11-12, one host, in-process)

- 100,000 registered identities: 5.722 s; page 500 → 545.8 ms; fleet revocation 7,267.65 ms.
- Cross-organization authorization: 500/500 allowed; p50 4.06 ms, p95 11.19 ms, p99 70.20 ms.
- Replay: 100/100 denied.
- Durable store: after restart, trust persists and a consumed nonce is still refused.

Scope: in-process, no HTTP/TLS or network; registered identities are not active agents.
