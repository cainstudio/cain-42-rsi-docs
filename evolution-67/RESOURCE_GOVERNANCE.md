# Resource Governance

## Tracked

- Worker processes and RSS (measured via psutil).
- Startup time and task throughput per fleet size.
- Provider tokens/cost (records; zero without a real provider).
- Mission `tool_calls` and wall time.
- Per-child operation budget.
- Concurrency (`max_workers`, `SpecialistPool.max_concurrency`).

## Enforced

| Control | Enforced |
|---|---|
| Fleet worker bound | yes |
| Child operation budget | yes |
| Concurrency bound | yes |
| Mission tool_calls | yes |
| Wall time / mission lease | yes |
| Provider cost/latency skip | configured |
| Memory/CPU per worker | no cgroup limit |
| Global multi-parent quota | no |
| Monetary budget (real) | no real spend |

## Scale reality

100 workers ≈ 10.6 GB summed RSS. The 250+ gate is BLOCKED because 250 × ~106 MB ≈ 26 GB exceeds the host.
A bounded autoscaler must be sized from measured RSS, not worker count alone.

## Cost

No real provider and no money spent. Do not quote a cost-per-task.
