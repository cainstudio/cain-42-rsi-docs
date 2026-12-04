# Multi-Model

Implementation: `cain/aos/models.py`. Tests: E64/E65 model tests.

## Status

| Item | Status |
|---|---|
| Provider-neutral interface | implemented |
| Mock provider, failure/timeout/fallback | implemented and tested |
| Cost accounting (mock) | implemented |
| Real provider adapter | **BLOCKED** — no credentials configured |
| Model roles (planner, coder, critic, verifier) | role strings exist; no real model is called |
| Data policy enforcement | not implemented |
| Context-window management | not implemented |
| Health checks / outage recovery | timeout + fallback only |

No vendor is named as supported. A mock provider is a test double, not an integration.

## Control separation

`Proposal` has `authoritative=False`, `executable=False`, `grants_authority=False`. `validate_proposal` rejects
a proposal that claims authority. `MissionAuthority` imports no model module. A model can propose a plan; the
composition validator and deterministic authority decide.

## Tested behaviour

- provider failure → next provider
- timeout → retry / next provider
- cost above config → skip provider
- no provider → `ProviderError`
- proposal cannot claim authority

## What a real integration must add

1. One real provider with credentials and a recorded request/response.
2. Provider-specific parameter/provenance capture and usage reconciliation.
3. Rate-limit handling with backoff.
4. Data-handling policy (what may leave the tenant).
5. A cross-provider reviewer whose disagreement yields `NOT_VERIFIED`.

E65 does not fabricate any of these.
