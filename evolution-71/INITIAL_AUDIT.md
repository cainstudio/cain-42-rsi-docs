# Evolution 71 — Initial Audit

- Branch `evolution-71`, from `evolution-70` at `f0a37f25e`.
- E70 implementation `876248375`, audit `07dc9c129`, replica `f0a37f25e`.
- Reproduced: **23/23** E68+E69+E70 tests; E70 gates 11/7/2; E68 16/3/1; E69 11/8/1.
- E70 endurance: 163.46 worker-hours, 1.02 verified productive hours; 1,000 workers; 100k logical identities.
- E70 HA: leader kill 10.89 s; cold restart 3.8 s; 40/40 lab.

## Findings

- E70 productive utilization was **0.62%** because each worker ran one short task and idled; the metric also excluded verification work.
- A second bug surfaced during E71: idle workers from mission A could be selected for mission B; the grant was not bound to the task mission. Fixed in `authority.authorize(mission_id=...)` and `_idle_for`.
- Only one local model call existed; three local models are available and were benchmarked.
- E70 tasks at high process counts exceeded leases under CPU oversubscription; this is a scheduling constraint, not a productivity gain.
