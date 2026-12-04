# Mission Engine

Implementation: `mission_graph.py` (E66), `planning.py`, `reference_missions67.py`.

## Model

Nodes: STRATEGIC, SUBGOAL, MILESTONE, TASK, VERIFICATION, DELIVERABLE, RECOVERY.
Status: PENDING, READY, RUNNING, COMPLETED, VERIFIED, FAILED, BLOCKED, CANCELLED.

Operations: add/decompose, `order` (cycle/unknown detection), `ready`, `critical_path` (longest weighted chain),
`invalidate` (transitive), `complete(verified=)`, `completion` (verified/total, blocked, unverified required).

## Completion

`completion_pct = verified nodes / total`. Agent-reported progress is not used. A COMPLETED mission additionally
requires the kernel's per-criterion evidence gate and, for tier ≥ 2 work, independent verification records.

## Reference missions

Each mission has a goal, tasks, a verification node, a plan, a fleet, verification records and a v4 bundle.
Three completed: repository analysis, data analysis, code fix with reference tests.

## Not implemented

- Thousands of task nodes executed end-to-end (graph computation is tested at 402 nodes; execution sets are small).
- Automatic planner (caller supplies the workflow).
- Parallel scheduler across the graph (fleet tasks are submitted sequentially by the parent).
- Deadline-based priority ordering.
