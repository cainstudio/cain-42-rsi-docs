# Operator Guide

## Local demo (no production impact)

```bash
python3 -m pytest tests/test_e66_aos.py -q
python3 scripts/evolution66/build_evidence.py
python3 scripts/evolution66/verify_e66_offline.py artifacts/e66/demo-bundle
```

ClawX locally:

```bash
export CLAWX_SITE_PORT=8481
export CLAWX_READ_TOKEN=local-read
export CLAWX_INGEST_TOKEN=local-ingest
export CLAWX_ADMIN_TOKEN=local-admin
export CLAWX_MISSION_STORE=/tmp/cain66-missions
export CLAWX_DEMO=1
python3 clawx-site/server.py
# open http://127.0.0.1:8481/missions
```

The page asks for the read token; enter `local-read` and tenant `org:demo`.

## Real provider (when authorized)

```bash
export OPENAI_API_KEY=...          # never commit
export CAIN_OPENAI_MODEL=gpt-4o-mini
python3 -c "from cain.aos.providers import from_env; print([s.name for s in from_env().configured()])"
```

Only then is a provider `REAL_PROVIDER`. Record one response in evidence before claiming integration.

## Supervisor

```python
from cain.aos.daemon import MissionSupervisor
class Ops:
    actor = "human:ops"
    def __call__(self, action, mission, detail): return action in {"RECLAIM_LEASE","NOTIFY_OPERATOR"}
sup = MissionSupervisor(enabled=True, authorizer=Ops(), callbacks={"RECLAIM_LEASE": reclaim})
print(sup.run_once(mission_id="msn-1", queue=q, kernel=k, lease=lease))
```

No action runs without `enabled=True`, an external authorizer and a callback. `SUSPEND_MISSION` is not wired
here; wire it to `kernel.suspend` only after review.

## Actual long run (on an authorized persistent host)

```bash
python3 - <<'PY'
from cain.aos.longrun import run_long_mission, FaultPlan
r = run_long_mission(hours=1, steps=3600, mode="ACTUAL",
                     faults=FaultPlan(worker_crash_at=(600,), duplicate_delivery_at=(1200,)))
print(r["report"])
PY
```

For 24/72/168 h, run under a supervisor with log rotation, a durable store outside `/tmp`, and an operator on
call. Record start/end timestamps and `elapsed_wall_s`; do not report virtual hours.

## Evidence

```bash
python3 scripts/evolution66/verify_e66_offline.py <bundle>
```

Exit 0 = VERIFIED. Do not accept a bundle with `NOT_VERIFIED`.
