# Capability Composition — Agentic 75

Reproduction: `artifacts/e65/capabilities.json` (probe). Implementation: `cain/aos/capabilities.py`,
`composition.py`, `runtime.py`, `sandbox.py`.

## Inventory (measured)

| Metric | Value |
|---|---|
| Catalogued | 75 |
| Importable engine module | 75 |
| Adapter-executable (`runner_for(...).run()`) | **74** |
| Failure | `CAIN-A75-002` (`labpreflight`) — no `review`/`attest` entrypoint |
| Executed in reference missions | 11 distinct SKUs |

`CAIN-A75-002` was investigated: its package builds a lab preflight state (`samples.base_state`) but exposes no
`review(records)` or `attest(run)` function, so the generic adapter cannot call it. It is left as a known gap
rather than wrapped in a fake entrypoint.

## Manifests

Each SKU records: identity, version, input/output schema, required permissions, identity, authority, memory
context, tools, dependencies, resources, estimated runtime, risk, side effects, retry, idempotency, verification,
evidence format, runtimes, frameworks, availability, implementation status, test status, limitations, engine
module, entrypoint and test paths.

## Selection

`CompositionEngine` validates a caller-supplied workflow: eligibility (allowlist, family, callability, risk),
duplicate/unknown step ids, unknown dependency edges, cycles, aggregate risk and resource estimate. It is
explainable: the plan lists each step, its dependencies, risk and digest.

There is **no automatic planner** in E65. Capability selection is supplied by the caller or a future proposal
layer. Gate G16 remains PARTIAL.

## Composition across stages

The reference missions run 3–4 engines sequentially. Where one engine's output would feed the next, the adapter
does not currently transform it; each engine runs on its own sample record. Therefore E65 does **not** claim
schema compatibility across a pipeline. Provenance is preserved at the step level (decision id, record digest,
artifact digest).

## Fallback

A missing/ineligible capability raises and names the reason. The recovery engine may propose an alternative
only when the caller supplies one. There is no silent substitution and no "activate all 75".

## Sandbox

E64's `BubblewrapSandbox` can execute an adapter (no network, read-only repo, private workspace, rlimits,
timeout). The E65 long-run harness is synthetic and in-process, so it is not a sandbox demonstration. The E64
sandbox probes remain the isolation evidence.

## Honest wording

> 74 of 75 engines can be invoked through the AOS adapter on their own sample records. Composition validates
> eligibility, dependencies and risk. It does not prove cross-engine schema compatibility, and it does not
> choose capabilities on its own.
