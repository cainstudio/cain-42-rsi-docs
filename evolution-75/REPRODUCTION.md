# Reproduction

```bash
python3 -m pytest tests/test_e75_aos.py tests/test_e75_missions.py tests/test_e75_security.py -q
python3 scripts/evolution75/build_artifacts.py
python3 scripts/evolution75/build_bundle.py
python3 scripts/evolution75/verify_e75_global.py artifacts/e75/bundle --json
```

`build_artifacts.py` runs local models, missions, the security lab and one cross-host task. It changes no production
configuration and makes no paid model call.
