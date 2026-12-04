# E70 Endurance

New E70 run (`artifacts/e70/endurance-latest.json`):

| Metric | Value |
|---|---|
| Workers requested/registered | 1,000 / 1,000 |
| Wall clock | 601.33 s |
| Aggregate worker-hours | **163.46** |
| Verified productive worker-hours | **1.02** |
| Verified execute tasks | 1,000 |
| Workers killed / alive after replacement | 3 / 997 measured |
| PSS | 4.29 GB |
| Latency p50 | 3.54 s |

Counters are separate: process-alive hours vs verified task execution time. No virtual clock. E70 adds 163.46 h to
the historical E68 1,018.29 h; the 10,000-hour target is not achieved.
