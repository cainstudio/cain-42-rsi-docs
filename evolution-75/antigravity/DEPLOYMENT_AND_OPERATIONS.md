# Evolution 75 — Part IX & XIII: Multi-Host Deployment & Verification Guide

## Reproducible Commands
```bash
pytest tests/test_cain2027_e75.py tests/test_cain2027_aos.py -q
python3 scripts/evolution75/antigravity/build_e75_all.py
python3 scripts/evolution75/antigravity/verify_e75_offline.py artifacts/e75/antigravity/bundle --json
```
