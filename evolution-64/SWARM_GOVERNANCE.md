# Swarm Governance

Implementation: `cain/aos/swarm.py`. Tests: E63 swarm tests, E64 I2/I17.

## Roles

Commander, planner, researcher, coder, verifier, security, analyst, memory curator, resource manager,
red-team, reviewer, executor. Logical roles; no claim that each needs a separate model.

## Task contracts

`AgentAssignment` carries agent id, role, mission id, parent, authority envelope, depth, status and results.
The envelope has capabilities, side-effect classes, tool-call ceiling, depth ceiling and resource map.

## Attenuation

`attenuation_ok(parent, child)` returns violations for capability, side-effect, tool-call, depth and resource
expansion. `delegate` refuses on any violation. There is no override.

Structural limits: depth from the contract (default 1), children per parent (default 4), parent must be active.
Revocation walks descendants.

## Result validation

A result is accepted only with `claimed_success` **and** non-empty evidence. A false completion claim is rejected
and the agent is suspended. This is tested (A21, I8 in E63).

## What is not implemented

- **Per-child operation authorization.** The envelope governs what a child may be delegated, not each call it
  makes. A child that holds a capability can invoke it through the runtime as the mission agent; the runtime
  authorizes the capability, not the child identity.
- **Collusion detection.** Two agents agreeing to lie is not modelled.
- **Independent verification requirement by risk.** The mission supports verifier roles, but the runtime does not
  force a second agent to verify high-risk output.
- **Credential separation.** All agents share the mission's process and memory.
- **Cross-process execution.** Delegation is a governance record; agents are not processes.

These are named rather than papered over. The E63 test ``test_swarm_attenuation_and_evidence_requirement`` and
lab A19–A24 cover the implemented part.

## Recommended E65

1. Per-child operation tokens: the child gets a scoped token that the runtime checks before a call; the mission
   agent's token does not work for the child's task id.
2. Risk-tiered independent verification: a high-risk output is rejected unless a verifier role with a different
   agent id submits a second evidence record.
3. Collusion-resistant evidence: each agent signs its own result with a distinct key, and the supervisor checks
   for identical output digests across supposedly independent agents.
4. Parent revocation propagation with a generation number, so a stale child cannot continue after the parent is
   revoked mid-task.

Until then, describe the swarm as "bounded delegation with attenuation and evidence-gated acceptance", not as a
secure multi-agent runtime.
