# Resource Governance

Implementation: `budget.py`, `providers.py`, `workers.py`, `daemon.py`.

## Tracked

Provider cost/tokens (provider usage), tool calls, wall time, per-child operation budget, worker concurrency,
retries, queue attempts. ClawX RESOURCE/COST events display usage.

## Enforced

| Control | Enforced |
|---|---|
| Mission `tool_calls` limit | yes |
| Wall time / lease expiry | yes |
| Per-child operation budget | yes (signed grant) |
| Worker concurrency | yes (pool bound) |
| Provider cost/latency skip | yes (router config) |
| Storage/network/compute quotas | no |
| Per-agent monetary budget | no (one mission governor) |
| Automatic cheaper-plan recommendation | no |

## Budget expansion

Requires an external authorizer with an identity; anonymous callables are refused. An agent cannot raise its
own budget. A mission pauses on `BudgetDenied`.

## Cost anomaly detection

The supervisor flags a budget dimension at ≥90% used. That is a threshold, not anomaly detection.

## Economic honesty

No money was spent. `cost_usd` comes from mock/stub providers (0) or configured per-1k prices. There is no
cost-per-verified-outcome figure and none is claimed.
