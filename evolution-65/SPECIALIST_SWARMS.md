# Specialist Swarms

Implementation: `cain/aos/swarm.py` (E63). Tests: E63 swarm tests, E65 I4.

## Roles

Commander, planner, researcher, coder, verifier, security, analyst, memory curator, resource manager, red-team,
reviewer, executor. Logical roles; no claim that each needs a separate model or process.

## Implemented

- Explicit task assignment with a role and an authority envelope.
- Attenuation at delegation for capabilities, side effects, tool calls, depth and resources.
- Structural limits: max depth, max children, parent must be active.
- Revocation walks descendants.
- Result acceptance requires claimed success **and** non-empty evidence; otherwise the agent is suspended.
- Parent-child links are stored and exposed in the snapshot (used by the intelligence snapshot).

## Not implemented

| Requirement | Status |
|---|---|
| Parallel execution | not implemented; steps and agents run sequentially |
| Per-child operation authorization | absent; the envelope governs delegation, not each call |
| Independent verification enforced for high-risk work | not enforced by the runtime |
| Self-approval through a second identity | not detected; two agent ids can be created by the same caller |
| Collusion detection | not implemented |
| Replay of a child result | evidence string is not bound to a nonce |
| Cross-tenant delegation | prevented structurally (one mission, one root) but not tested adversarially beyond A24 |
| Credential isolation | shared process/keyring |

## Why this matters

The E65 spec asks for teams that cannot escalate. Attenuation and revocation are real. Per-operation authority
and independent high-risk verification are not. A specialist with a capability can invoke it through the
runtime as the mission agent; the runtime authorizes the capability, not the specialist identity. Do not
describe the swarm as a secure multi-agent boundary.

## E66 recommendation

1. Per-child scoped token checked by the runtime before each call.
2. Risk-tiered second verifier with a distinct identity and its own key.
3. Signed child results; duplicate-digest detection to flag collusion.
4. Generation numbers on delegation so a revoked parent invalidates children mid-task.
