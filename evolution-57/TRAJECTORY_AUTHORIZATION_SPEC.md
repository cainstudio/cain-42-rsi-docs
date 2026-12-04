# Trajectory-wide authorization

Code: `cain/causal_authority/policy.py::evaluate`, state `TaskState` keyed by the TASK node bound in every delegation, so all agents and sub-agents of a task share one state.

Inputs (all structured, none from model reasoning): action tool/resource/amount, declared reads, sink, provenance tags; effective authority from the verified chain; remaining shared budget; task intent; history of authorized and committed actions in the task.

Rules evaluated together:
| Rule | Reason code |
|---|---|
| action / resource outside the delegated authority | ACTION_NOT_DELEGATED, RESOURCE_NOT_DELEGATED |
| amount above the remaining shared budget | BUDGET_EXCEEDED |
| tool outside the task's declared intent | TASK_DRIFT_ACTION_OUTSIDE_TASK_INTENT |
| resource owned by another org without a federation grant | CONFUSED_DEPUTY_RESOURCE_OF_ANOTHER_ORG |
| forbidden sequence anywhere earlier in the task (e.g. `secrets.read` → `email.send_external`) | PROHIBITED_COMBINATION:… |
| destructive pattern above its per-task limit | REPEATED_DESTRUCTIVE_OPERATION |
| information flow / aggregation / tenant mixing | see INFORMATION_FLOW_GOVERNANCE.md |
| high-risk action, or untrusted provenance steering a high-risk action | REQUIRE_APPROVAL |

Authorized-but-uncommitted actions count toward combinations (conservative); a rejected commit releases its pending entry. The same evaluation is repeated inside the commit transaction, so actions committed by other agents in the meantime are taken into account.

Limit: rules are explicit patterns written by the operator; nothing infers intent from text.
