# Whole-Lifecycle Governance

Implementation: `cain/aos/governance.py`, `cain/aos/kernel.py`, `cain/aos/runtime.py`,
optional `cain/enforcement_fabric/`.

## Separation the code keeps

| Stage | Who | Evidence |
|---|---|---|
| Agent proposal | caller / plan | `PLAN_CREATED` |
| Policy decision | `MissionAuthority` (deterministic) | `DECISION` with typed outcome |
| Execution authorization | `Decision.executable` | decision digest bound to operation |
| Runtime enforcement | `GovernedRuntime.execute` | `EXECUTION_ATTEMPTED` |
| Observed result | runtime effect observer | before/after SHA-256 |
| Verified outcome | `kernel.verify_criterion` + offline verifier | `CRITERION_VERIFIED` + bundle |

No LLM appears in any of these stages. The only non-deterministic component is the engine under review,
and its output is recorded as an opinion.

## The 20 governed points, mapped

| # | Governance point | Mechanism |
|---|---|---|
| 1 | Mission acceptance | `contract.validate()` + `create` |
| 2 | Agent selection | contract `agent_identity`; operation refuses another agent |
| 3 | Identity validation | contract binding; optional E62 gate |
| 4 | Capability discovery | registry manifests |
| 5 | Capability activation | `authorize_capability` |
| 6 | Plan approval | `PLAN_REVIEW` state; approval requirements |
| 7 | Delegation | `swarm.attenuation_ok` |
| 8 | Memory access | tenant + mission filters |
| 9 | Skill activation | `SkillRegistry.activate` (VERIFIED only) |
| 10 | Resource allocation | `ResourceGovernor` |
| 11 | Tool invocation | runtime step, decision required |
| 12 | External data access | not implemented as a separate gate; a capability's side-effect class is recorded |
| 13 | Durable state changes | effect observer before/after |
| 14 | Recovery | `RecoveryEngine` decisions |
| 15 | Replanning | supervisor → `REPLANNING`; contract unchanged |
| 16 | Mission expansion | `authorize_expansion` (external) |
| 17 | Human approvals | `request_approval` / `approve` |
| 18 | Mission completion | evidence-gated transition |
| 19 | Memory retention | stored policy; no scheduler |
| 20 | Skill publication | human approver required |

Points 12 and 19 are partial. They are not claimed as complete.

## Rules the code enforces

- **An LLM must not decide its own authority.** There is no LLM call in `governance.py`.
- **Memory must not create authority.** Records carry `grants_authority: false`.
- **A capability must not create authority.** Activation is mission-scoped and outside the allowlist is rejected.
- **A previous success must not create permanent permission.** There is no "trusted now" flag; every step asks again.
- **A delegated agent must not expand authority.** Envelope subset check.
- **A longer mission is not more trusted.** No trust accumulation by elapsed time.
- **A completed subtask does not authorize unrelated work.** Each step has its own decision.
- **Unknown/stale/revoked follows safe behaviour.** Typed non-executable outcomes; no recovery to ALLOW.

## E62 integration

`MissionAuthority(e62_gate=...)` calls `EnforcementGate.pre_authorize(capability, parameters)` for the
operation. A gate refusal makes the mission decision non-executable even if the mission policy said ALLOW.
The gate is **optional** and is **not configured by default** in the reference missions, because the E62
gate needs a pinned issuer commit and a populated identity registry. The code path exists and is exercised
by E62's own tests; the AOS reference missions run without it. Do not claim "end-to-end E61 identity on every
AOS step" — that requires wiring the gate, which a deployment must do explicitly.

## Determinism

For identical authenticated inputs and identical policy/revocation/budget state, `authorize_operation`
produces the same outcome and digest. The nonce and decision id are random by design (anti-replay), so the
dictionary differs; the decision is what must be deterministic. External state that changes the outcome:
revocation view, budget, policy version, clock (expiry). Those are documented, not hidden.
