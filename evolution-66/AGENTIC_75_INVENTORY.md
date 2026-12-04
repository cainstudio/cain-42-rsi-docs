# Agentic 75 Inventory

Reproduction: `artifacts/e66/capabilities.json`. Probe: import each engine and run its own sample through
`review`/`attest`.

## Result

| Metric | Value |
|---|---|
| Catalogued | 75 |
| Importable | 75 |
| Adapter-executable | **74** |
| Gap | `CAIN-A75-002` (`labpreflight`) |
| Executed in demo/reference missions | 11 distinct SKUs |

## CAIN-A75-002

`cain_a75_engines/labpreflight/engine.py` builds a lab preflight state (`samples.base_state`) but exposes no
`review(records)` or `attest(run)`. The generic adapter cannot invoke it. We did not wrap a fake entrypoint.
It remains a documented gap; adding an adapter requires a real engine interface.

## Per-engine documentation

The manifest for each SKU records: engine module/source, callable flag, test paths, side-effect class, risk,
retry and idempotency posture, input/output schema, required authority, dependencies, resources, verification
and limitations. `artifacts/e66/capabilities.json` is the machine-readable inventory.

## Production readiness

Adapter-executable ≠ production-ready. All 74 adapters run on their own sample records; they are review engines,
and the AOS adapter does not pipe one engine's output into another. Do not claim cross-engine pipeline
compatibility or that a sample run is a customer assessment.

## Selection

`CompositionEngine` validates a caller-supplied set (allowlist, callability, risk, dependencies, cycles). There
is no automatic requirement-to-capability planner and no blind activation of all 75.
