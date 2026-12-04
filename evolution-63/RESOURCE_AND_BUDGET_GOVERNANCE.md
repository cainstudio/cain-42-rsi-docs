# Resource and Budget Governance

Implementation: `cain/aos/budget.py`. Tests: `test_budget_denies_and_refuses_anonymous_authorizer`,
`test_supervisor_detects_no_progress_and_budget_stop`, lab A25/A26, invariants I9/I20.

## Dimensions

`tokens, model_calls, tool_calls, compute_s, wall_time_s, storage_mb, network_calls, external_cost_usd, agents,
retries, memory_entries`.

An unknown dimension is refused at construction. A negative limit is refused.

## Enforcement

- `consume(dim, amount)` raises `BudgetDenied` when the amount exceeds the remaining limit.
- `try_consume` returns a boolean.
- `exhausted()` lists dimensions at zero.
- `near_threshold(dim)` compares used/limit to `approval_threshold` (default 0.8).
- `emergency_reserve` is stored but **not** enforced as a separate carve-out; it is a documented parameter, not
  a tested behaviour. Stated so nobody assumes it works.

The runtime consumes `tool_calls` before each step. `wall_time_s` is checked by the supervisor. The other
dimensions are recorded in the snapshot but not enforced by the runtime. This is partial enforcement and is
labelled as such.

## No self-expansion

`authorize_expansion` requires:

1. a known dimension;
2. a non-negative new limit;
3. a callable authorizer **with an `actor` attribute**;
4. that actor non-empty and not `agent`/`self`/`system`;
5. that actor different from the requester;
6. the authorizer returning true.

A bare lambda has no `actor` and is refused. This is what lab A26 exercises: an agent passes
`lambda *a: True` and the expansion is refused before the lambda is called.

## The four kinds of change

| Kind | Meaning | Who can do it |
|---|---|---|
| MISSION_CONTINUATION | keep going inside the existing budget | allowed deterministically |
| MISSION_EXPANSION | change objective/scope | new contract version, external principal |
| RESOURCE_EXPANSION | raise a numeric limit | external authorizer (code above) |
| AUTHORITY_EXPANSION | add permissions | external authorizer, and never by this module |

`MissionAuthority.authorize_expansion` implements the same distinction and refuses an anonymous authorizer.
It returns `HOLD_FOR_APPROVAL` when none is supplied.

## Measured

A25: over-budget consumption refused (`BudgetDenied`). A26: self-expansion refused. I20: over-budget refused.
I9: continuation is ALLOW while authority expansion is HOLD/refused.

## Limits

- Per-agent and per-capability budgets are modelled as separate `ResourceGovernor` instances if a caller
  creates them; the runtime uses one mission governor. There is no automatic hierarchical allocation.
- No currency model. `external_cost_usd` is a number a capability declares; nothing verifies a real charge.
- Spend approval above the emergency reserve is not enforced because the reserve is not enforced.
