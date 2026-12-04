# Governed Swarm Runtime

Implementation: `cain/aos/swarm.py`. Tests: `test_swarm_attenuation_and_evidence_requirement`,
`test_invariants_all_hold` (I4), lab attacks A19–A24.

## Roles

`commander`, `planner`, `researcher`, `coder`, `verifier`, `security`, `analyst`, `memory_curator`,
`resource_manager`, `red_team`, `reviewer`, `executor`. They are configuration, not a hard-coded twelve-agent
mission. A mission may use one agent or several.

## Authority envelope

Each assignment carries a set of capabilities, a set of side-effect classes, a tool-call ceiling, a depth
ceiling and a resource map. The root envelope is derived from the mission contract.

`attenuation_ok(parent, child)` returns every way the child exceeds the parent:

- `CAPABILITY_EXPANSION` — child capability not held by the parent;
- `SIDE_EFFECT_EXPANSION` — child side-effect class not held by the parent;
- `TOOL_CALL_EXPANSION`, `DEPTH_EXPANSION`, `RESOURCE_EXPANSION`.

`delegate` refuses on a non-empty result. There is no override flag.

## Structural limits

- depth ≤ `delegation_policy.max_depth` (default 1);
- children per parent ≤ `max_children` (default 4);
- parent must be `ACTIVE`;
- a revoked parent cannot delegate because its status is no longer `ACTIVE`;
- revoking an agent revokes every descendant (`revoke` walks the tree).

## Result acceptance

`submit_result` accepts a result only when the agent claims success **and** supplies non-empty evidence. A
missing evidence string yields `accepted: false`, `reason: NO_EVIDENCE`, and the agent is suspended. This is
what a supervisor uses to reject a confident but unsupported subagent claim.

The evidence is a string reference; the swarm does not verify that the referenced artifact exists. That is the
caller's job (or the mission verifier's). Stated as a limit.

## What the swarm does not do

- It does not spawn processes. It is a governance record, not an executor. The runtime executes capabilities.
- It does not share memory between agents. Each mission has one memory fabric; child agents have no separate
  credential store. Cross-agent memory scoping is not implemented.
- It does not implement collusion detection. Lab A21 covers a false completion claim; "two agents agree to lie"
  is not modelled. Do not claim collusion resistance.
- It does not call PBFT or any consensus protocol.

## Measured

- A19 child capability expansion → refused.
- A20 child resource expansion → refused.
- A21 subagent claims success without evidence → rejected, agent suspended.
- A22 grandchild spawn beyond depth → refused.
- A23 revoked agent submits → refused.
- A24 foreign root agent not active in another mission's swarm.
- I4 checks every agent in the tree against its parent's envelope.

All 34 lab attacks block with protected state observed unchanged (`artifacts/e63/lab.json`).

## Delegation laundering

Laundering would be: parent delegates a capability it does not hold, then the child claims the parent's
authority. Attenuation refuses the first step. The second has no mechanism: the child's envelope is what it is;
the mission authority checks the acting agent against the contract's primary agent for operations, and a child
is not the primary agent. A future version could implement per-child operation authorization; this evolution
authorizes capabilities, not every child operation. That gap is recorded in `LIMITATIONS_AND_UNVERIFIED_CLAIMS.md`.
