# Evolution 68 — Provider Integration Report

## Status

**Live provider execution: BLOCKED.** No `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `GEMINI_API_KEY`/`GOOGLE_API_KEY`,
`HF_TOKEN`/`HUGGINGFACE_API_KEY`, and no reachable Ollama endpoint are present in this environment. **0 real model
calls were made.** A local HTTP stub is never represented as a real provider.

## Adapters implemented

| Adapter | Wire format | Auth | Structured output | Tool calls | Cost accounting |
|---|---|---|---|---|---|
| OpenAI-compatible | `POST /chat/completions` | `Authorization: Bearer` | JSON + required keys | yes | per-1k in/out |
| Anthropic | `POST /v1/messages` | `x-api-key`, `anthropic-version` | JSON + required keys | text blocks | per-1k in/out |
| Google Gemini | `POST /models/{model}:generateContent?key=` | API key query | JSON + required keys | `functionCall` parts | per-1k in/out |
| Hugging Face router | `POST /v1/chat/completions` | `Authorization: Bearer` | JSON + required keys | OpenAI shape | configurable |
| Ollama (local) | `POST /api/chat` | none | JSON + required keys | no | configurable |

Common: request/response digests, latency, retries, rate-limit handling (`429` + `Retry-After`), auth failure
classification, explicit execution class (`REAL_PROVIDER`, `LOCAL_HTTP_TEST`, `MOCK_PROVIDER`, `REPLAY`,
`SIMULATION`, `BLOCKED`, `ERROR`), credential redaction, and a public configuration view that never includes a key.

## Executed selftest (`artifacts/e68/providers.json`)

- OpenAI-compatible stub: `LOCAL_HTTP_TEST`, 37 input / 19 output tokens, no secret in result.
- Gemini stub: `LOCAL_HTTP_TEST`, 37 / 19 tokens.
- Hugging Face stub: `LOCAL_HTTP_TEST`, 37 / 19 tokens.
- Error paths: `ProviderAuthError` on 401, `RateLimited` on 429.
- Governed stub mission: worker proposed → CAIN authorized → coordinator called the adapter → a different-field
  worker validated the JSON → mission `COMPLETED` (2/2 tasks verified) → evidence bundle offline VERIFIED.
- No-provider mission: `FAILED`; model call recorded `BLOCKED / PROVIDER_NOT_CONFIGURED`; evidence VERIFIED.

## Governance

The model is never authority. A worker sends a signed `MODEL_REQUEST` bound to its task ticket; the coordinator
checks ticket, mission state and model budget before the call. The output is returned as data, never executed, and
is validated by a different agent. Token/cost usage is persisted per mission and bounded by
`max_model_calls` and `max_cost_usd`.

## What would make this PASS

Set one provider credential (or a reachable Ollama), run:

```bash
python3 scripts/evolution68/provider_selftest.py
```

and record a mission whose model call has `execution_class = REAL_PROVIDER`, non-zero tokens and an independent
validation. Until then G008 remains BLOCKED and G009 PARTIAL.


## Real local open-weight model (2026-11-13)

A `TransformersProvider` adapter runs `HuggingFaceTB/SmolLM2-135M-Instruct` on CPU. It is a real model, not a stub:
`execution_class = REAL_PROVIDER`, 1 call, real prompt/generated token counts, latency recorded, cost 0 (no provider
billed). A governed mission (`scripts/evolution68/local_model_workforce.py`) completed: worker proposed → CAIN
authorized → coordinator called the model → a different-field worker validated the text (`validate_text`) → evidence
bundle v5 VERIFIED. The model is 135M parameters; output quality is not claimed and validation is structural/safety,
not semantic truth. Remote providers remain BLOCKED.
