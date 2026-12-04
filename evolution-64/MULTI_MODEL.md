# Multi-Model Orchestration

Implementation: `cain/aos/models.py`. Tests: `test_model_*`, `test_proposal_cannot_claim_authority`.

## Status

- **Mock provider: implemented and tested.**
- **Real provider: BLOCKED.** No model credentials exist in this environment. No vendor is claimed as supported.

## Design

A `ModelRequest` names a role, prompt, context, token limit, temperature and timeout. A `ProviderConfig` binds a
provider to roles and limits (`max_cost_usd`, `max_latency_s`, `priority`). `ModelOrchestrator.propose` tries
providers in priority order, retries `max_retries` times, and moves on after a timeout or error. It records
tokens, latency, cost, model id, version, parameter hash and output hash for every successful call.

The result is a `Proposal` with `authoritative=False`, `executable=False`, `grants_authority=False`. There is no
conversion from `Proposal` to `Decision`. `validate_proposal` rejects a proposal that claims authority, uses a
disallowed role, or is empty.

## Why models are outside the control path

The central rule is that no LLM may decide its own authority. If a model could produce an executable decision,
prompt injection would become privilege escalation. The deterministic `MissionAuthority` reads the contract,
the registry, the revocation view and the budget; it does not import `models.py`.

A model may be used by a future planner to **propose** a workflow. That workflow must still pass
`CompositionEngine.compose` (eligibility, cycle, risk) and `MissionAuthority` per step. The proposal layer does
not exist yet; E64 only provides the provider interface and the invariant that a proposal is not a permission.

## Cost accounting

`cost_total()` sums calls, input/output tokens and USD across successful calls. Failures are not billed in this
mock. A real provider adapter must reconcile against the provider's own usage records; do not assume this
accounting is authoritative for billing.

## Failure handling

| Condition | Behaviour |
|---|---|
| Provider raises | try next provider / retry |
| Timeout | try next provider / retry |
| Cost above config | skip provider |
| Latency above config | skip provider |
| No provider | `ProviderError` with the last errors |

## What must be true before claiming multi-model support

1. At least two real providers integrated with credentials.
2. A recorded integration test for each (request → response → cost → provenance).
3. A deterministic validator that rejects a proposal trying to add a capability or raise risk.
4. A cross-provider reviewer where disagreement yields `NOT_VERIFIED`, never an average.
5. Data-handling policy per provider (what may leave the tenant).

None of these exist yet. The honest grade for multi-model is "interface + mock; real integration BLOCKED".
