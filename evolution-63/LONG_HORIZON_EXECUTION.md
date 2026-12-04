# Long-Horizon Execution

Implementation: `cain/aos/composition.py` (graph), `cain/aos/supervisor.py` (progress), `cain/aos/kernel.py`
(checkpoints), `cain/aos/benchmark.py` (lengths 10/50/100/250).

## Planning model

Missions are dependency-aware graphs of steps. The engine supports hierarchical plans only to the extent the
caller supplies a flat graph with explicit edges; there is no automatic goal decomposition. This is a real
limitation: the "planner" is the caller. What the runtime guarantees is that a supplied plan is ordered,
cycle-free, risk-checked and eligibility-checked before execution.

Supported graph operations: explicit dependency edges, cycle detection, topological order, aggregate resource
estimate, aggregate risk, side-effect inventory, per-step verification label and approval flag.

Not implemented: critical-path analysis with time estimates, alternative plans, automatic subgoal
decomposition, hierarchical replanning. The docs list these as future work rather than claiming them.

## Supervisor

`ProgressSupervisor` keeps a sliding window of `(step_id, outcome, payload)` and detects:

- **NO_PROGRESS** — the last `no_progress_limit` observations are all `FAILED`/`DENIED`/`SKIPPED`;
- **REPEATED_ACTION** — the same step+payload signature occurs `repeat_limit` times;
- **BUDGET_EXHAUSTED** — reported by the governor;
- **TIME_OVERRUN** — elapsed beyond `max_wall_time_s`;
- **STALE_EVIDENCE** / **CONFLICTING_SUBAGENT_RESULTS** — supplied by the caller (not inferred).

Verdicts: `CONTINUE`, `REPLAN`, `STOP`. `REPLAN` transitions the mission to `REPLANNING`; `STOP` to `PAUSED`.
The supervisor cannot change the objective, the risk, the allowlist or the budget. It has no such API.

## Stopping conditions

A mission stops when the objective is completed (with evidence), impossible (repeated failure → REPLAN →
human), unsafe (contract violated → DENIED), unaffordable (budget → PAUSED), cancelled, or awaiting approval.

It does **not** stop just because it has run a long time, unless `max_wall_time_s` is set. It does not reward
elapsed time.

## Measured long-horizon behaviour

Synthetic harness (`benchmark.py`), crash injected at 40% of the mission:

| Length | AOS steps dispositioned | Recovered | Verified completion | False success |
|---|---|---|---|---|
| 10 | 10 | yes | yes | no |
| 50 | 50 | yes | yes | no |
| 100 | 100 | yes | yes | no |
| 250 | 250 | yes | yes | no |

Baselines: A (single agent, no state) completed 12 of 410 total steps across runs; B lost all progress at the
crash; C recovered 4/4 but produced 1 false success. See `NEW_GENERATION_AGENT_BENCHMARK.md`.

These numbers measure control behaviour on a synthetic workload, not intelligence. The workload's failures are
deterministic and its "retry" always succeeds on the second attempt, which is a simplification.

## Honest scale statement

The kernel has been run to 250 steps, not to hours of wall time, not across processes, and not across hosts.
"Extended horizon" here means many steps with durable recovery, not unbounded operation.
