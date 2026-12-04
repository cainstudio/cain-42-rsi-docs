# Multi-Model Intelligence

## What this evolution implements

A **design and an interface requirement**, plus one Agentic 75 review engine:

- `CAIN-A75-013` (`modelorchestration`) reviews a supplied multi-model orchestration record.
- The mission contract is provider-neutral. Nothing in `cain/aos/` names a model vendor.
- Model selection can be expressed as a mission `constraint` (e.g. "no external model"), but the runtime does
  not enforce a model policy because it does not call a model.

## What this evolution does not implement

- No provider client, no API key handling, no model router.
- No measured comparison of models on planning, coding, research or verification.
- No "independent critic" loop. There is no generator/verifier pair because there is no generator.
- No provenance capture of model identity/version/parameters in the mission journal.

Any claim that CAIN AOS "orchestrates multiple models" today would be false. The repository's own agent
tooling (external to AOS) uses models; AOS does not.

## Why this is the honest choice

A model in the control path would make the authorization non-deterministic, which contradicts the central
rule: **no LLM may decide its own authority.** The place for models is proposal and synthesis, not decision.
The E63 runtime therefore executes deterministic capability adapters and leaves model-driven planning to a
future proposal layer that cannot authorize.

## Design for Evolution 64

```
mission objective
      │
      ▼
PROPOSER (any model, untrusted)  ── plan proposal (not executable)
      │
      ▼
CompositionEngine.validate()     ── eligibility, risk, dependencies, cycle-free
      │
      ▼
MissionAuthority                 ── deterministic decision
      │
      ▼
GovernedRuntime                  ── executes adapters, records evidence
```

Recorded per model call (future): provider, model id, version, parameters hash, prompt hash, output hash,
cost, latency, and whether the output was accepted by a verifier. A model output is `ASSERTED`, never `VERIFIED`,
until an independent deterministic check accepts it.

## Grading position

Multi-model intelligence is graded **not implemented** in `FINAL_REPORT.md`. The interface is documented; the
engine exists as a review-only capability; the runtime does not use it for control.
