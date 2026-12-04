# Long-Duration Testing

Evidence: `artifacts/e67/benchmark.json` (`endurance`).

| Test | Mode | Result |
|---|---|---|
| Short real mission | ACTUAL | **~8.0 s elapsed**, recovered, completed |
| 10,000-hour scenario | ACCELERATED | 10,002 virtual hours, 0.08 s wall, completed |
| 720 / 1,000-hour scenarios | ACCELERATED | <0.1 s wall, completed |
| Actual 1 h | BLOCKED | not run |
| Actual 24 h | BLOCKED | not run |
| Actual 72 h | BLOCKED | not run |
| Actual 168 h | BLOCKED | not run |

Fleet runtime is real (100 processes for ~3 minutes during the scale test), but that is not a long mission.

## Why actual soaks are blocked

Shared production host, no persistent supervisor, no provider credentials, and no authorization for days-long
resource consumption. Running them requires a dedicated host, an operator on call, log rotation and a durable
store.

## Reproduce a real run

```bash
python3 - <<'PY'
from cain.aos.longrun import run_long_mission, FaultPlan
r = run_long_mission(hours=1, steps=3600, mode="ACTUAL",
                     faults=FaultPlan(worker_crash_at=(600,), duplicate_delivery_at=(1200,)))
print(r["report"]["elapsed_wall_s"], r["report"]["completed"])
PY
```

Do not report virtual hours as elapsed operation.
