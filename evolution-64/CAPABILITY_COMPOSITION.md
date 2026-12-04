# Capability Composition — Agentic 75

Reproduction: `artifacts/e64/capabilities.json` (`summary`, `adapter_probe`).
Implementation: `cain/aos/capabilities.py`, `cain/aos/composition.py`, `cain/aos/runtime.py`.

## Inventory result

| Metric | E64 measured |
|---|---|
| Catalogued SKUs | 75 |
| Importable engine module | 75 |
| Executable through the AOS adapter | **74** |
| Adapter failures | `CAIN-A75-002` (`labpreflight`) — exposes no `review`/`attest` |
| Distinct SKUs executed in reference missions | 11 |

Each manifest records engine module, source path, callable flag, test paths, side-effect class, risk, retry and
idempotency posture. The 74/75 result is re-probed by importing each engine and running its own sample record
through its own entrypoint. A catalog `DELIVERABLE` label is not used as evidence.

## Selection

`CompositionEngine.compose` takes a workflow and a mission contract and:

1. resolves each SKU and checks eligibility (allowlist, family, callable, risk);
2. rejects unknown or duplicate step ids;
3. rejects dependencies on unknown steps;
4. detects cycles;
5. topologically orders;
6. estimates resources and aggregate risk;
7. refuses if aggregate risk exceeds mission risk;
8. digests the plan.

The engine does not select capabilities on its own. Selection is supplied by the caller or a proposal layer.
This is the E63 G16 PARTIAL that remains partial: there is no automatic requirement-to-capability planner.
What exists is an **explainable selection record**: the plan names each SKU, its dependencies, its risk and
why it was admitted (eligibility result), and the digest binds it.

## Fallback

If a capability is missing or not callable:

- `compose` raises `CompositionError` naming the SKU and the reason;
- the runtime cannot conjure a substitute;
- `recovery.RecoveryEngine` may propose `ALTERNATIVE_CAPABILITY` when the caller supplies alternatives, but it
  does not pick one itself.

There is no silent substitution.

## Incompatible combinations

Not implemented as a type system. Input/output schemas are declared but not unified across engines, because the
adapters run each engine on its own sample record rather than piping one engine's output into the next. Do not
claim schema compatibility across the composition.

## Side effects and idempotency

Manifests declare `side_effect` (none, local_artifact, filesystem, database, network, external) and
`idempotency`. In practice all 74 adapters are `local_artifact` — they write a JSON record to the mission
workspace. That is why the reconciliation mechanism can observe them. A future network/DB capability would need
its own observation point.

## Why not activate all 75

A mission authorizes a set, not a catalog. Activating everything would:

- exceed the budget;
- widen the attack surface for no benefit;
- make the evidence bundle harder to verify.

The reference missions use 3–4 capabilities each. The smallest sufficient set is chosen by the caller and
checked by the engine.
