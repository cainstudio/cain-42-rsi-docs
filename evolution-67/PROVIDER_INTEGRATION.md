# Provider Integration

Implementation: `cain/aos/providers.py`. Evidence: `artifacts/e67/benchmark.json` (`provider`).

## Status

| Item | Status |
|---|---|
| OpenAI-compatible / Anthropic / Ollama adapters | implemented |
| Execution records (request id, class, timestamps, tokens, cost, retries) | implemented |
| Capability registry (context, output, streaming, tools, JSON) | implemented |
| Model discovery | Ollama `/api/tags`; others report unsupported |
| Health probe | implemented |
| Real provider configured and called | **BLOCKED** — no credentials/endpoint |
| Local HTTP stub | exercised (`LOCAL_HTTP_TEST`) |

## Execution record

Each successful call yields: provider, model, kind, execution_class, text, tokens in/out, cost, latency, response
digest, status, request_id, started/completed timestamps, retry_count, verification_status,
tool_calls. Records are included in `provider_records.json` and checked by the v4 verifier.

## Credentials

Environment only (`OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `CAIN_OLLAMA_URL`). Never passed to workers, never
logged, redacted in errors, absent from public metadata and evidence. The v4 verifier rejects records containing
`sk-`, `bearer`, `authorization:` or `api_key`.

## Classes

`REAL_PROVIDER`, `LOCAL_HTTP_TEST`, `MOCK_PROVIDER`, `REPLAY`, `SIMULATION`. A test adapter is not upgraded.
Mock fallback requires `allow_mock=True` and is recorded.

## Honest statement

> The provider architecture is real and tested against a local HTTP server. No real model provider was called.
> Real integration and real cost accounting remain BLOCKED until credentials and an endpoint are configured.

## Unblock

Set one provider key/endpoint, run one request, and record the model/version, tokens, cost, request id and
response digest. That record must exist before any public claim of real model execution.
