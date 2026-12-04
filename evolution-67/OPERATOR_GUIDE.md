# Operator Guide

## Local demo

```bash
python3 -m pytest tests/test_e67_aos.py -q
python3 scripts/evolution67/build_evidence.py
python3 scripts/evolution67/verify_e67_offline.py artifacts/e67/demo-mission/evidence
```

## Run a real worker

```python
from cain.aos.childauth import ChildAuthority
from cain.aos.fleet import DistributedFleet
ca = ChildAuthority(mission_id="msn-1", root_id="agent:coordinator")
f = DistributedFleet(authority=ca, root="/tmp/fleet-1", max_workers=4)
w = f.spawn(worker_id="w1", role="analyst", capabilities=["ANALYZE"], max_ops=10, ttl_s=300)
r = f.submit(worker_id="w1", task_id="t1", operation="scan_text",
             parameters={"text": "TODO x"}, capability="ANALYZE")
print(r["sha256"])
f.shutdown_all()
```

Use `isolation="bwrap"` for filesystem/network isolation.

## Fleet sizing

Measure RSS first. This host: 100 workers ~10.6 GB. Set `max_workers` below the memory limit; never disable the
bound.

## Provider

Set `OPENAI_API_KEY`/`ANTHROPIC_API_KEY` or `CAIN_OLLAMA_URL`, then:

```python
from cain.aos.providers import from_env
r = from_env(); print(r.probe_health())
```

Record one real response before claiming integration.

## ClawX local

```bash
export CLAWX_SITE_PORT=8481 CLAWX_READ_TOKEN=local-read CLAWX_ADMIN_TOKEN=local-admin
export CLAWX_INGEST_TOKEN=local-ingest CLAWX_MISSION_STORE=/tmp/cain67-missions CLAWX_DEMO=1
python3 clawx-site/server.py
# http://127.0.0.1:8481/missions
```

## Endurance

Run only on an authorized persistent host with a supervisor, log rotation and a durable store. Use
`mode="ACTUAL"` and report `elapsed_wall_s`. 1/24/72/168-hour gates remain BLOCKED until then.
