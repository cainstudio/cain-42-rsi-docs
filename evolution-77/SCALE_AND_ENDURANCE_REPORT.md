# Evolution 77 — Scale and Endurance Report

## Five-state accounting
| State | Count |
|---|---:|
| PERSISTED | 1,000,411 |
| SCHEDULED | 411 |
| EXECUTED | 410 |
| COMPLETED | 410 |
| INDEPENDENTLY_VERIFIED | 410 |

**Persistence is not execution.** 1,000,000 rows were inserted in
`16.3932s`
(61000.9 rows/s,
256.93 MB SQLite WAL database).
Only the measured tasks above were executed.

## Real execution
- 250 sequential DAG tasks, each calling the real Agentic75 engine and re-executed by a distinct verifier.
- 100 independent tasks on 8 concurrent threads: **100/100 verified**.
- Distinct SKUs executed: **75/75**.

## Recovery
- SIGKILL exit: `-9`
- Duplicate side effects: `0`
- Cross-host: `NOT_RUN_SSH_REACHABILITY_ONLY` (SSH reachable:
  `True`).

## Endurance
- Real E77 wall-clock campaign: **60.0s**, 59 cycles,
  59 independently verified tasks.
- 1h, 6h, 24h, 72h, 168h: **BLOCKED / NOT RUN**.
- No virtual clock was converted into elapsed time.

## Agent ladder
1,000 agent **records** with all 11 attributes were provisioned. This is not 1,000 concurrent OS
processes. Actual concurrent execution was 8 threads. 1,000 agent processes are **BLOCKED**.
