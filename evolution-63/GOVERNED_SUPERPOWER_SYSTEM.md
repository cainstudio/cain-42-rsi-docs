# Governed Superpower System

"Superpower" here means a measurable runtime capability, never unlimited authority. Each of the 15 is
implemented, has state, permissions, failure behaviour and a test. None of them grants the agent more
privilege than the mission contract already gave it.

| # | Superpower | Implementation | State | Permission | Failure | Test |
|---|---|---|---|---|---|---|
| 1 | Extended horizon | `kernel.py` checkpoints + `journal.py` | mission state, checkpoint seq | resume own mission | `NO_CHECKPOINT`, digest mismatch | `test_checkpoint_resume_and_tamper_refusal` |
| 2 | Persistent memory | `memory.py` | 9 classes, provenance | own tenant | quarantine, tombstone | `test_memory_*` |
| 3 | Dynamic capability acquisition | `composition.add_capability` | plan digest | contract allowlist | `CompositionError` | `test_composition_refuses_*` |
| 4 | Specialist delegation | `swarm.py` | assignment, envelope | parent's subset | `DelegationError` | `test_swarm_attenuation_*` |
| 5 | Parallel execution | dependency graph in `composition.py` | topological order | none (scheduling) | cycle refused | `test_composition_refuses_*` |
| 6 | Failure recovery | `recovery.py` | attempts, backoff | bounded retries | denial/partial escalated | `test_recovery_never_retries_*` |
| 7 | Strategic replanning | `supervisor.py` → `REPLAN` | observation window | plan only | cannot change contract | `test_supervisor_detects_*` |
| 8 | Verified skill formation | `skills.py` | skill versions | publish requires human | `SkillRejected` | `test_skill_requires_verification_*` |
| 9 | Resource intelligence | `budget.py` | per-dimension used/limits | external authorizer | `BudgetDenied` | `test_budget_denies_*` |
| 10 | Multi-model intelligence | `model_orchestration` interface (below) | model roster | advisory | no model in control path | not exercised (honest) |
| 11 | Continuous self-monitoring | `supervisor.py` | progress ratio, repeats | none | STOP/REPLAN | `test_supervisor_detects_*` |
| 12 | Cross-session continuity | `kernel.resume` | checkpoint | own mission | tamper refused | `test_checkpoint_resume_*` |
| 13 | Proactive work | lease window check (I19) + `proactive` engine | lease start/end | explicit scope | outside window refused | `test_invariants_all_hold` (I19) |
| 14 | Evidence-grounded completion | `kernel._require_completion_proof` | criteria + evidence | completion | `COMPLETION_UNVERIFIED` | `test_kernel_completion_*` |
| 15 | Knowledge transfer | `skills.catalog` + provenance fields | verified skill only | publish/rollback | unverified refused | `test_skill_requires_*` |

## Superpower 10 (multi-model) — what exists and what does not

There is a provider-neutral **interface** requirement in the specification. This evolution does not call a
model provider, and it must not pretend to. What exists:

- the Agentic 75 `modelorchestration` engine (CAIN-A75-013), which reviews a supplied orchestration record;
- a design in `MULTI_MODEL_INTELLIGENCE.md`;
- no model router, no API keys, no measured model comparison.

Multi-model orchestration is therefore **not** graded as implemented. It is an interface plus a review engine.

## Capability activation protocol

```
agent requests capability
        │
        ▼
registry.eligible(contract, sku)        ← contract terms, callability, risk
        │
        ▼
MissionAuthority.authorize_capability() ← allowlist, revocation, approval, budget, optional E62 gate
        │
        ├── ALLOW → runtime may execute; budget consumed; journal DECISION
        └── anything else → step DENIED/WAITING; no engine call
```

The agent cannot call `authorize_capability` for itself in a way that produces `ALLOW` outside the contract:
the function reads the contract, and there is no field the caller can set on the manifest to change eligibility.

## Resource costs

Every manifest declares `tool_calls`, `compute_s`, `wall_time_s`, `external_cost_usd` estimates. The runtime
consumes `tool_calls` before a step. The other dimensions are records, not enforced, except `wall_time_s`
via the supervisor. That asymmetry is stated so a reader does not assume full enforcement.

## Benchmarks

The measurable benchmark for the whole system is `cain/aos/benchmark.py`; per-superpower micro-benchmarks do
not exist. Reporting per-superpower latency would be inventing numbers. See `NEW_GENERATION_AGENT_BENCHMARK.md`.
