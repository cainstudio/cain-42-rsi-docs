# Evolution 81 — Changelog

## Baseline

- Predecessor: Evolution 80 at `cab2fa162` (branch `evolution-80`).
- E79 baseline preserved at `f4449aa7913623bc034fa4434ca96c2a2919a889`.
- E80 tests: 30 passed; E80 offline verifier
  `True`.

## Added

- `cain/cain2027/e81/` — core, registry, models, durable, workforce, resources, killswitch,
  sandbox, memory, evidence, evaluation, capacity, crosshost, clawx, endurance, acceptance,
  services, lab (3 modules), CLI-ready runners.
- `scripts/evolution81/` — systems, bench, memory, capacity, crosshost, endurance, evidence,
  docs, standalone verifier, remote worker.
- `tests/test_e81_core.py`, `test_e81_durable.py`, `test_e81_memory.py`, `test_e81_evidence.py`,
  `test_e81_models.py`, `test_e81_evaluation.py`, `test_e81_platform.py`.
- `docs/evolution-81/` — the 23 required deliverables.
- `artifacts/e81/` — raw rows, signed bundle, acceptance matrix.

## Changed

- No existing E80/E79 module was modified. E80's Gate/Identity/statistics are imported, not forked.
- E79's local model runtime is imported for weight loading; the E81 layer normalises its
  `LOCAL_MODEL_INFERENCE` label to `REAL_LOCAL_MODEL` so real calls are counted once.

## Preserved

- E79 and E80 evidence, bundles and reports are untouched.
- No production file, DNS record, credential, Stripe object or customer record was modified.

## Measurements recorded here

See the artifact index: `artifacts/e81/` (baseline, workforce, model health/evaluation,
specialist competency, sandbox, security lab, recovery drill, mission, collaboration benchmark,
memory evaluation, capacity, cross-host, endurance, verification, second host, ClawX state,
acceptance matrix, cost report, replication).
