# Reproduction

```bash
# 1. Verify the E73 baseline
python3 scripts/evolution73/verify_e73_offline.py artifacts/e73/bundle --json

# 2. Run the E74 tests
python3 -m pytest tests/test_e74_aos.py tests/test_e74_missions.py tests/test_e74_security.py -q

# 3. Regenerate all measured artifacts and mission bundles
python3 scripts/evolution74/build_artifacts.py

# 4. Build and self-verify the signed global bundle
python3 scripts/evolution74/build_bundle.py

# 5. Verify a single mission bundle offline
python3 scripts/evolution74/verify_e74_offline.py artifacts/e74/missions/software_engineering/bundle --json

# 6. Verify the global bundle offline
python3 scripts/evolution74/verify_e74_global.py artifacts/e74/bundle --json
```

No step writes to production, DNS, Stripe, customer data or a public site. The only external replication target is the
existing non-production development replica.
