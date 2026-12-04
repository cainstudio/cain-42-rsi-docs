# Strategic Planning and Replanning

Implementation: `cain/aos/planning.py`, `cain/aos/intelligence.py`, `cain/aos/supervisor.py`.
Tests: `test_contract_amendment_*`, `test_plan_versions_*`, `test_goal_drift_*`, E63 supervisor tests.

## Separation of powers

| Artifact | Who changes it | Effect |
|---|---|---|
| Plan version | agent/planner | changes the workflow, not authority |
| Mission contract | named external approver only | changes objective/scope/risk/allowlist, versioned |
| Authorization | deterministic `MissionAuthority` | allows or refuses each operation |

A model-generated plan is a `Proposal`; it is never a decision. A plan amendment is recorded but cannot widen
the contract. A contract amendment requires `approved_by`, a reason, and produces a new version; the original
contract object is not mutated and its digest is kept in the amendment history.

## Plan versioning

`PlanRegistry.create()` accepts exactly one initial plan. `amend()` requires a non-empty reason, appends a
version `n+1`, and digests `(mission, version, plan_digest, reason, author, approver, created_at)`.
`history()` returns all versions. The offline verifier recomputes each digest and requires contiguous versions.

## Goal drift

`GoalDriftDetector` is lexical and deterministic:

```
objective tokens = objective + constraints + declared scope
overlap = |objective ∩ step| / |step|
overlap < threshold  → drift, action REPLAN
empty step           → HOLD
```

Measured on a hand-written sample (4 drift, 3 legitimate): 4/4 detected, 0 false positives. This is a small
sample of a lexical rule, not semantic understanding. It is a guardrail that forces a replan; it does not
rewrite the mission.

## Replanning flow

```
failure/drift → journal record → supervisor verdict REPLAN → mission REPLANNING
             → new PlanRegistry version (reasoned)
             → if objective/scope/risk changes: contract amendment by a named approver
             → MissionAuthority revalidates each step
```

If the change requires more authority, the mission cannot proceed until the contract is amended and reissued.
The system never treats "we have been running longer" as a reason to expand.

## Mission intelligence

`MissionIntelligence.snapshot()` returns a deterministic projection:

- objective, contract version, plan version, state;
- completed / pending / blocked milestones;
- observed events, hypotheses (plan/decision/approval events), verified criteria;
- risks (failures, pending approvals, inactive lease);
- confidence = 0.6·verified criteria + 0.25·budget headroom + 0.15·failure penalty.

The agent's self-report is not the snapshot; the runtime's records are.

## Limits

- Drift detection is keyword overlap; a sophisticated off-mission step may pass.
- No automatic plan generation; the caller or a future proposal layer supplies plans.
- No alternative-plan search or critical-path scheduling.
- The contract amendment workflow records approval but does not verify the approver's identity beyond a string.
