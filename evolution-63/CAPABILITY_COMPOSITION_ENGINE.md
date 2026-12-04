# Capability Composition Engine

Implementation: `cain/aos/composition.py`. Tests: `test_composition_refuses_out_of_contract_and_cycles`,
`test_reference_missions_complete_and_verify_offline`.

## What a composition is

A `CompositionPlan` is:

- an ordered set of `PlanStep`s (step id, SKU, name, dependencies, side effect, risk, verification, approval flag);
- a topological order;
- a resource estimate (`tool_calls`, `compute_s`, `wall_time_s`, `external_cost_usd`);
- an aggregate risk;
- the side-effect classes present;
- a SHA-256 digest over the plan.

It is a plan. It is not a permission. The runtime asks `MissionAuthority` for each step.

## Algorithm

1. Resolve every SKU through the registry.
2. Run `eligible(contract, sku)`; refuse the whole composition on the first ineligible SKU.
3. Add explicit ordering edges from `extra_dependencies`; refuse an edge that names an unknown step.
4. Refuse a step that depends on an unknown step (a silently dropped dependency is an unordered workflow).
5. Detect cycles with a DFS colouring; raise `CompositionError("dependency cycle: …")`.
6. Topologically sort.
7. Sum resource estimates, take the maximum risk, collect side-effect classes.
8. Refuse if the composition risk exceeds the mission risk.
9. Digest the plan.

## Dynamic composition

`add_capability(plan, contract, sku, step_id, depends_on)` rebuilds the composition under the **same**
contract. If the new capability would raise the aggregate risk above the mission risk, the rebuild raises.
To legitimately raise risk or add an out-of-allowlist capability, the mission needs a new contract version
or an expansion decision; `MissionAuthority.authorize_expansion` refuses self-authorization and requires an
external principal.

`risk_increase(plan, contract)` is available for callers that want to detect it before rebuilding.

## Measured compositions

The three reference missions (`cain/aos/missions.py`) are real plans:

| Mission | SKUs |
|---|---|
| software_engineering | A75-024 coding gate, A75-009 R&D change, A75-010 failure-driven fix, A75-054 trace bench |
| research_analysis | A75-005 research provenance, A75-032 retrieval provenance, A75-004 proof-carrying change |
| multi_agent_business | A75-063 chat approval, A75-022 wallet mandate, A75-006 swarm delegation, A75-026 signed deliverable |

All three complete and their bundles verify offline. The engines run on their own sample records; the
mission demonstrates the control path, not a customer assessment.

## What is **not** claimed

- The illustrative compositions in `A75_COMPOSITIONS` are examples, not proven workflows.
- No schema compatibility is proven beyond "the adapter passes the record the engine's own sample function
  produced". Cross-engine data flow would need per-engine input construction, which this evolution does not do.
- There is no planner that invents a composition. Plans are supplied by the caller. A future evolution can add
  a proposal layer, but it must be a proposal, not an authorization.
