# E70 Productivity Bottleneck

Computed from the raw E70 task/worker database (`artifacts/e71/productivity-bottleneck.json`):

| Metric | Value |
|---|---|
| Worker-hours | 163.89 |
| Execute busy | 3,676 s |
| Verification busy | 3,629 s |
| Execute utilization | **0.623%** |
| Total busy utilization | **1.238%** |
| Idle share | **98.76%** |
| Tasks per worker (p50) | 1 |
| Task p50 | 3.54 s |

Cause: one short task per worker, then idle for ~600 s. Verification work was real but excluded from the E70
"productive" counter. Model latency, coordinator failure and worker failure were not the cause in that run.
