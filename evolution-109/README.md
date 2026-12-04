# Evolution 109 — reproduction

Everything is standard-library except `cryptography` (already a repository dependency for Ed25519).

```bash
# 0. baseline (historical verifiers are read-only)
python3 scripts/evolution108/verify_e108_offline.py clawx-site/evidence/e108-hidden-rules-2026-11-19
python3 clawx-site/evidence/e107-organism-experiments-2026-11-19/verify_e107_offline.py \
        clawx-site/evidence/e107-organism-experiments-2026-11-19
python3 -m pytest tests/test_e107_experiment.py -q

# 1. E109 unit tests
python3 -m pytest tests/test_e109_core.py -q

# 2. full campaign (~15 min: 400 benchmark runs, efficiency curve, transfer,
#    memory, metacognition, collective, governance)
python3 scripts/evolution109/run_e109.py all

# 3. full hypothesis / experiment ledgers (one world per family)
python3 scripts/evolution109/build_ledgers.py

# 4. evidence bundle + manifest + standalone verification
python3 scripts/evolution109/build_bundle.py

# 5. verify the bundle from a clean directory (stdlib only, no CAIN imports)
cd clawx-site/evidence/e109-open-world-causal-2026-11-19
python3 verify_e109_offline.py .
```

Artifacts:

| path | contents |
|---|---|
| `artifacts/e109/results.json` | every section and raw row |
| `artifacts/e109/sealed_specs.json` | sealed set with SHA-256 commitment |
| `artifacts/e109/HYPOTHESIS_LEDGER.json` | every hypothesis considered, BIC, posterior, validation |
| `artifacts/e109/EXPERIMENT_LEDGER.json` | every experiment performed |
| `clawx-site/evidence/e109-open-world-causal-2026-11-19/` | public bundle |
| `docs/evolution-109/` | CAIN Studio mirror + design |

Sealed commitment:

```
8e7f8d25b3b39d9b86cdb1bb0cb0761c1ddfa3c80f3a7d189b812ecf51fd5977
```

Changing a family, seed or count in `sealed_generator.py` changes the commitment. The verifier checks
that the commitment in `PREREGISTRATION.json` matches the generator and the shipped sealed set.
