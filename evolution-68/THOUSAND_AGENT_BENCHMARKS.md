# Thousand-Agent Benchmarks

Evidence: `artifacts/e68/scale.json`, `artifacts/e68/endurance.json`.

## Real process scaling (fork mode, 8 vCPU / 30 GB host)

| Workers | Registered | Tasks OK | Startup | PSS |
|---|---|---|---|---|
| 250 | 250 | 250 | 2.9–3.6 s | 1.16–1.75 GB |
| 500 | 500 | 500 | 5.7–8.3 s | 2.63–2.81 GB |
| **1,000** | **1,000** | **1,000** | **12.5–18.6 s** | **5.13–6.15 GB** |

RSS summed per process was much higher (93.7 GB at 1,000) because shared pages are counted repeatedly; PSS is
the honest measure of incremental memory. Both are recorded.

## Comparison

- exec-based workers: 1–100 real, 187 s startup at 100, ~106 MB RSS each.
- fork-based workers: 1,000 real, 12.5 s startup, ~5.1 MB PSS each.

## Not achieved

- 5,000 workers: extrapolated PSS ~25 GB, above available memory. BLOCKED.
- 10,000/100,000/1,000,000 aggregate worker-hours: targets, not reached.
- Model inference throughput: no provider configured.

## Interpretation

This demonstrates real process scale and authorization overhead for a local fleet. It does not demonstrate
model-driven agent work, multi-datacenter scheduling or long-duration stability.


## Fabric extension (2026-11-13)

| Workers | Fields | Work tasks | Verified | Startup | Wall | PSS | Evidence |
|---|---|---|---|---|---|---|---|
| 100 | 10 | 100 | 200 | 1.2 s | 4.8 s | 463 MB | VERIFIED |
| 250 | 12 | 250 | 500 | — | 28.3 s | 1,129 MB | VERIFIED |
| 500 | 12 | 500 | 1,000 | 41.4 s | 31.0 s | 2,243 MB | VERIFIED |
| 1,000 | 12 | 1,000 | 2,000 | 42.5 s | 125.7 s | 4,412 MB | VERIFIED |

These are real OS processes forked from a pre-loaded zygote, each with its own identity key, credential, grant and
per-operation ticket. Tasks are deterministic text operations, not model inference. The 100-worker demo records
100/100 cross-field verifications. 5,000 workers is BLOCKED by memory (~4.4 GB PSS at 1,000).
