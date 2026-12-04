# Mission Engine

Implementation: `cain/aos/mission_graph.py`, `planning.py`, `kernel.py`. Tests: `test_graph_*`,
`test_completion_*`, `test_plan_versions_*`.

## Hierarchy

`NodeKind`: STRATEGIC, SUBGOAL, MILESTONE, TASK, VERIFICATION, DELIVERABLE, RECOVERY.
A strategic/subgoal/milestone node may `decompose` into children; a task may not.

Each node carries: id, title, kind, dependencies, duration estimate, risk, status, assignee, verification
requirement, deliverable and metadata. Status: PENDING, READY, RUNNING, COMPLETED, VERIFIED, FAILED, BLOCKED,
CANCELLED.

## Dependency-aware execution

- `order()` topologically sorts and refuses cycles and unknown dependencies.
- `ready()` lists nodes whose dependencies are COMPLETED or VERIFIED.
- `invalidate(node)` marks the node and every transitive dependent BLOCKED and records the reason/history.
- `completion_pct` is verified nodes / total; `all_verified` requires every node VERIFIED.
- `critical_path()` is the longest weighted dependency chain by estimate (planning estimate, not latency).

Measured on a 402-node synthetic DAG: order + critical path in ~3 ms, path 402 nodes, 1,600 estimate-seconds.
This measures graph computation, not execution.

## Contracts and plans

- The original `MissionContract` is immutable; amendments require a named external approver, a reason and a
  new version. Original digest stays in the amendment history.
- `PlanRegistry` stores contiguous plan versions with reasons and digests.
- A plan never grants authority; `MissionAuthority` decides each step.
- Goal drift is lexical and forces REPLAN; it does not edit the contract.

## Task prioritization and scheduling

Ready nodes are sorted by id. There is **no** priority field or deadline scheduler in the graph. Deadlines are
recorded in metadata and checked by the supervisor for overdue milestones. Do not claim resource-aware
scheduling beyond `ready()` + the queue.
