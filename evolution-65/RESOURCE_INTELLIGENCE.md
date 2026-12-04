# Resource Intelligence

Implementation: `cain/aos/budget.py` (E63/E64), `models.py` cost fields, `clawx.py` RESOURCE/COST events.

## Accounting

| Dimension | Recorded | Enforced |
|---|---|---|
| tool_calls | yes | yes (runtime + long-run governor) |
| wall_time_s | yes | supervisor / duration check |
| tokens / model_calls | model usage events | no model provider |
| cost_usd | mock provider; ClawX COST events | no real spend |
| compute_s, storage_mb, network_calls, agents, retries, memory_entries | declared | not enforced |

The asymmetry is deliberate honesty: only what is enforced is claimed as enforced.

## Budgets

- `ResourceGovernor.consume` raises `BudgetDenied` at the limit.
- `exhausted()`/`near_threshold()` support alerts and pause decisions.
- Expansion requires an external authorizer with an identity; an anonymous callable is refused.
- The runtime pauses a mission on budget denial; the long-run runner does the same.

## Cost-aware behaviour

The model orchestrator can skip a provider whose cost or latency exceeds its config. Capability selection is
not cost-optimized automatically; the caller chooses the plan. No automatic "cheaper plan" recommendation is
implemented, and none is claimed.

## Productivity

Defined as verified useful outcomes, not actions or tokens. The benchmark reports verified completion, false
success, recovery and evidence completeness. It does not report cost per verified outcome because the harness
spends no money.

## Missing

- Real monetary metering and invoices.
- Human intervention cost.
- Storage/network quotas.
- Forecast based on observed rate.
- Budget reallocation between agents (one mission governor; per-agent governors exist but are not wired).
