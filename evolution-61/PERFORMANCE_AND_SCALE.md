# E61 Performance and Scale

Local single-process measurements on the build host, 2026-11-13. **Not production capacity.**

Source: `artifacts/e61/bench.json`; reproduce with `python3 -m cain.identity_federation.cli bench`.

| Identities | Build s | Resolve p50/p95/p99 ms | Credential verify p50/p95/p99 ms | Revocation p50/p95/p99 ms | Peak MB |
|---:|---:|---|---|---|---:|
| 100 | 0.109 | 0.0103 / 0.0162 / 0.0288 | 0.4746 / 0.6201 / 0.6571 | 0.2645 / 0.3442 / 0.3791 | 0.4 |
| 1,000 | 1.191 | 0.0094 / 0.0150 / 0.0276 | 0.4111 / 0.5319 / 0.6128 | 0.2259 / 0.2986 / 0.3310 | 1.9 |
| 10,000 | 12.111 | 0.0104 / 0.0157 / 0.0326 | 0.4533 / 0.5942 / 0.6802 | 0.2438 / 0.3273 / 0.4272 | 17.2 |

## Not measured

- 100,000 identities (not run; memory/time not provisioned).
- Multi-host or production throughput.
- Network federation handshake latency (no real federation transport).
- Key rotation overhead under load.
- Evidence storage growth over time.
- MCPGate end-to-end overhead in the production proxy (the gate is local, not wired).

The numbers are reproducible on this host but will vary. Do not quote them as production SLAs.
