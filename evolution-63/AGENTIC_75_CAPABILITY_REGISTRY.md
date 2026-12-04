# Agentic 75 Capability Registry

Implementation: `cain/aos/capabilities.py`. Data: `artifacts/e63/capabilities.json`.
Test: `test_registry_inventories_all_75`.

## Manifest

Each SKU has a `CapabilityManifest` with the fields the specification requires: sku, name, category, version,
description, capability type, input/output schema, required permissions, identity, authority, memory, tools,
dependencies, resources, estimated runtime, risk, side effects, retry, idempotency, verification, evidence
format, runtimes, frameworks, availability, implementation status, test status, limitations, engine module,
entrypoint, source path, callable flag and test paths.

Manifests are derived from the catalog and **verified against the filesystem and import system**:

```python
exists      = Path(source_path).exists()
callable_ok = exists and importlib.util.find_spec(module) is not None
tests       = repository tests matching the SKU
implementation_status = IMPLEMENTED if callable_ok and tests else IMPLEMENTED_BUT_UNVERIFIED ...
```

## Measured inventory (2026-11-13)

| Metric | Value |
|---|---|
| Catalogued | 75 |
| Importable engine module | 75 |
| Executable through `runner_for(sku).run()` | **74** |
| Adapter failure | `CAIN-A75-002` `labpreflight` — no `review`/`attest` |
| Dedicated per-SKU tests | `tests/test_a75_*.py` |

`artifacts/e63/capabilities.json` records the per-SKU status, engine module, side-effect class and test paths.
The catalog's `DELIVERABLE` label is not used as evidence; the registry's own status is.

## States

`CapabilityState`: DISCOVERABLE, ELIGIBLE, AUTHORIZED, AVAILABLE, ACTIVATED, EXECUTING, VERIFIED,
SUSPENDED, REVOKED, FAILED.

The runtime records the authorization decision and execution result in the journal. The registry itself
does not hold mutable activation state: activation is a mission-scoped fact, not a global permission. This
avoids the failure mode where a capability activated once remains "available" to every later mission.

## Eligibility

`eligible(contract, sku)` refuses when:

- the SKU is unknown;
- the contract has a non-empty allowlist and the SKU is not on it (`NOT_IN_MISSION_ALLOWLIST`);
- the contract has families and neither the category nor the capability type matches (`FAMILY_NOT_PERMITTED`);
- the engine is not callable (`ENGINE_NOT_CALLABLE`);
- the mission risk is `low` and the capability risk is `high`/`critical` (`RISK_EXCEEDS_MISSION_RISK`).

Eligibility does not grant authority. It only says the contract's own terms do not exclude the capability.
`MissionAuthority.authorize_capability` still decides, and can refuse for budget, revocation or approval.

## Why activation cannot expand authority

Activation is not a mutation of the agent's permission set. There is no code path that writes a capability
into the contract. A mission that needs a capability outside its allowlist must obtain a new contract
version or an explicit expansion decision (`MissionAuthority.authorize_expansion`), which requires an external
authorizing principal. Invariant I3 checks that no capability outside the allowlist is eligible.

## Limits

- Risk and side-effect classes are heuristic labels assigned from product metadata, not a formal taint analysis.
- "Callable" means an importable adapter exists; it does not mean the engine is correct.
- A per-SKU dedicated test may test the engine's rules, not the AOS adapter. The adapter is tested separately by
  `test_registry_inventories_all_75` and the 74-engine probe recorded in `artifacts/e63/capabilities.json`.
