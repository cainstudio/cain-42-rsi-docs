# E72.1 — Measured results

All values below are copied from `artifacts/e72/crosshost/crosshost.json`,
`artifacts/e72/longrun/longrun.json`, `artifacts/e72/endurance/endurance.json` and
`artifacts/e72/benchmark/benchmark.json`. Nothing here is a projection.

## Cross-host and reboot

| Measurement | Value |
|---|---|
| Hosts | build host A + Vultr development replica B (`45.76.169.191`) |
| Shared state | PostgreSQL on A, reached by B through an authenticated SSH reverse tunnel |
| M1 | 8 tasks, 8/8 produced on one host and verified on the other |
| M2 (failover) | 10 tasks, 10/10 verified, state `COMPLETED`, zero duplicate results |
| Failover fencing | 2 → 3 (monotonic) |
| Reboot | boot_id `e245c1ff…` → `2c1f80cc…`; uptime 1273 s → 80 s |
| M4 after reboot | 16/16 verified, `COMPLETED`; 1 task re-leased after the reboot (attempt 3) |
| Expired authority | 6/6 remaining tasks `BLOCKED` with `GRANT_REFUSED:GRANT_EXPIRED` |
| Stale fencing probe | rejected `STALE_FENCING:1!=0` |
| Ticket replay probe | rejected `TASK_NOT_LEASED` after the first accepted submission |
| Event chain | 155 events, chain verifies |
| Duplicate result rows | 0 |

## One-hour mission

- 2 host-sample chains (120 samples each, 30 s cadence) and 12 repository audit waves.
- Wall-clock: ≥ 3600 s (the controller enforces the deadline; evidence records actual elapsed).
- Every audit recomputed; host samples verified structurally (explicitly labelled).
- Checkpoints are hash-chained and re-verifiable.
- Productive hours are much lower than elapsed hours because sampling is duty-cycled. The exact figures are in
  `longrun.json` → `accounting`.

## Endurance

- Real E68 cluster: coordinator → node → forked workers; 6 concurrent workers under the resource cap.
- Work: cryptographic evidence computation + repository integrity audits, each independently recomputed.
- Cluster stopped and restarted mid-campaign on the same durable root.
- Exact process-alive, verified productive and idle hours are in `endurance.json`. The campaign does **not** reach
  500/1,000/5,000/10,000 verified productive hours.

## Benchmark

- 3 real local models, identical prompts, exact checkers, disjoint calibration/test, Wilson intervals.
- Tiny CPU models score near zero on exact-answer tasks; a tool-assisted system solves the deterministic families.
  That is evidence for tool use, **not** evidence of intelligence.

## What is still not done

- No network-partition injection against PostgreSQL.
- One reboot, one development replica, no soak.
- No remote model call (no credential/endpoint).
- No 6/24/72/168 h mission.
- No third-party audit, SOC 2, certification or hardware attestation.
