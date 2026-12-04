# Productivity and Utilization

E71 replaced one-task-per-worker with continuous producer+verifier work.

| Run | Workers | Wall | Worker-hours | Verified productive hours | Utilization |
|---|---|---|---|---|---|
| E70 baseline | 1,000 | 601 s | 163.89 | 1.02 | 0.62% |
| E71 small | 16 | 300 s | 1.332 | 1.213 | **91.04%** |
| E71 larger | 64 | 300 s | 5.320 | 4.105 | **77.18%** |

Counters: execute + verification + model time / worker process-alive time. No idle process is counted as productive.
The 16-worker run is CPU-saturated (8 vCPU); the 64-worker run pays context-switch/queue overhead.
