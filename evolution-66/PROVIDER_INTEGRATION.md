# Provider Integration

Implementation: `cain/aos/providers.py`. Tests: `test_http_provider_*`, `test_provider_auth_*`,
`test_no_provider_configured_*`; benchmark `http_adapter`.

## Status

| Item | Status |
|---|---|
| HTTP adapter architecture (OpenAI-compatible, Anthropic, Ollama) | implemented |
| Real provider credentials configured | **BLOCKED** — none present |
| Local HTTP adapter exercised | PASS, class `LOCAL_HTTP_TEST` |
| Mock provider | PASS, class `MOCK_PROVIDER` |
| Real inference claimed | no |

## Execution classes

`REAL_PROVIDER`, `LOCAL_HTTP_TEST`, `MOCK_PROVIDER`, `REPLAY`, `SIMULATION`. A test adapter is never labelled
real. A router never silently falls back to mock: mock is used only with `allow_mock=True`, and the substitution
is recorded with class `MOCK_PROVIDER`.

## Adapters

- OpenAI-compatible: `POST {base}/chat/completions`, `Authorization: Bearer`.
- Anthropic: `POST {base}/v1/messages`, `x-api-key`, `anthropic-version`.
- Ollama: `POST {base}/api/chat`, no key.
- `test_http`: OpenAI-shaped stub for adapter tests.

Request features: role, prompt, system, max tokens, temperature, timeout, JSON expectation and required keys.
Response: text, token counts, cost, latency, response digest, status, execution class.

## Credentials

Read from `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `CAIN_OLLAMA_URL` (plus optional base/model variables).
Keys are used only in headers. They are not logged, returned in errors, included in public metadata or written
to evidence. Errors are redacted. Tests assert this.

## Failure handling

- 401/403 → `ProviderAuthError`, no retry.
- 429 → `RateLimited` with `Retry-After`, bounded retry.
- timeout → retry / next provider.
- connection error → next provider.
- invalid structured output → provider error, not accepted.
- no provider → `ProviderError` (never a mock).

## Cost and tokens

`cost_total()` sums calls, input/output tokens and USD. A real adapter must reconcile against the provider's
usage; this accounting is not a billing authority.

## Measured

Local stub over real HTTP: 20 requests, p50 ~5.3 ms, p95 ~6.4 ms, execution class `LOCAL_HTTP_TEST`, cost $0.
This measures adapter overhead, not model latency.

## To unblock G40

Set a provider key or a reachable Ollama endpoint, run one request and record the response digest, tokens,
model/version and cost in `artifacts/e66/provider_live.json`. Until then, no real provider claim.
