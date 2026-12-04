# Developer quickstart

Tested from a clean virtual environment containing only `cryptography` (see `artifacts/evolution-57/report.json` → `clean_env`).

```bash
python3 scripts/evolution57/build_sdk.py /tmp/cain57-sdk
python3 -m venv /tmp/cain57-venv && /tmp/cain57-venv/bin/pip install -r /tmp/cain57-sdk/requirements.txt
/tmp/cain57-venv/bin/python -I /tmp/cain57-sdk/demo.py --out /tmp/cain57-demo
python3 /tmp/cain57-sdk/verify_causal_bundle.py /tmp/cain57-demo/bundle.json --roots /tmp/cain57-demo/roots.json
node /tmp/cain57-sdk/causal_verify.mjs /tmp/cain57-demo/bundle.json /tmp/cain57-demo/roots.json
```

The demo walks the 16 steps: principal grant → agent → sub-agent → limited delegation → authorized commit → prohibited combination denied → ancestor revoked → re-attempt denied → delayed commit after approval expiry rejected at commit → evidence bundle → independent verification → tamper → verification fails. Everything runs locally; the observer and all keys are generated per run (test identities).
