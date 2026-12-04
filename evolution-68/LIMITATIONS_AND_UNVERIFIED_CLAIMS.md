# Limitations and Unverified Claims — Evolution 68

Supported only by code and executed results in `artifacts/e68/`.

## Achieved

- 250 / 500 / **1,000 real pre-fork worker processes** with 0 task failures in the measured runs.
- Real remote worker process on a second host via SSH.
- Scheduler with placement and backpressure.
- Durable local evidence store with chained events, content-addressed artifacts and bundle index.
- Public ClawX demo route behind an explicit flag.
- SSH evidence anchoring to a second host with signed, chained receipts.
- 1,000-worker endurance runs: **5.56–6.76 aggregate worker-hours** (two runs; artifacts authoritative).

## Not achieved / BLOCKED

- **0 real model-provider calls.** No credentials/endpoint. Adapters only.
- **5,000 workers** — PSS would be ~25 GB; host has ~13 GB available.
- **10,000 aggregate worker-hours** — target, not reached.
- **1/24/72/168-hour actual missions** — not run.
- **Host reboot recovery** — not implemented.
- **Real issuer registry E2E** — PARTIAL.
- **Independent off-host anchoring** — different host, same administrative domain.
- **Production ClawX public API** — flag not enabled in production.
- **Operator controls / SSE** — read-only polling.
- **Third-party audit** — none.

## Claims not allowed

- "Thousands of AI agents doing model work." Workers execute deterministic tools; no model call.
- "Production-scale distributed system." Single host + one SSH host.
- "10,000 hours of operation." 5.56–6.76 worker-hours measured.
- "Independently anchored evidence." Same operator.
- "Real ClawX deployment." Not deployed.

## Environment

8 vCPU, 30 GB RAM, 285 GB disk; Python 3.14.4; no provider credentials; replica host 45.76.169.191 with 14 GB
free; 207.246.66.130 disk-full; 149.28.193.50 SSH closed.

---

## Fabric extension (appended 2026-11-13)

Achieved with executed evidence:

- 100 / 250 / 500 / 1,000 real worker processes, 200 / 500 / 1,000 / 2,000 independently verified tasks, all
  mission evidence bundles offline VERIFIED.
- 20/20 fabric adversarial scenarios blocked.
- Per-operation tickets, attenuation, replay refusal, budget exhaustion, worker kill/reassignment and coordinator
  restart recovery tested.
- AETHER-33 memory integrated; every hit carries `grants_authority:false`.
- ClawX durable store, tenant isolation and event-chain verification tested locally; not deployed.

Not achieved / BLOCKED:

- **0 real model-provider calls.** No credentials/endpoint. Live execution BLOCKED.
- **5,000 real workers** BLOCKED by memory (~4.4 GB PSS at 1,000).
- **1,000 / 10,000 aggregate worker-hours** are targets. The latest real endurance record is authoritative; no
  virtual clock is used.
- **Host reboot recovery** BLOCKED.
- **Independent off-host anchoring** PARTIAL (second host, same administrative domain).
- **E62 issuer registry end-to-end** PARTIAL.
- **ClawX public deployment** PARTIAL (implemented, locally verified, not deployed).
- Deterministic text operations are not model reasoning. Model output validation is structural, not semantic truth.
- Cross-field verification is enforced when requested; earlier 500/1,000 runs recorded 475/500 and 892/1,000
  cross-field edges because the exclusion used the task field rather than the producer field. The fix is in the
  current code; the 100-worker demo bundle records 100/100.
- No third-party audit.


## Local model vs remote providers (2026-11-13)

- A real local open-weight model (SmolLM2-135M, transformers, CPU) made one `REAL_PROVIDER` call in a governed
  mission; tokens and latency are recorded and the evidence bundle verifies offline. Cost is 0 because no provider is
  billed.
- **Remote** OpenAI / Anthropic / Gemini / Hugging Face API calls remain BLOCKED: no credentials. The adapters and
  error paths are exercised against a labelled `LOCAL_HTTP_TEST` stub only.
- The local model is 135M parameters, not a frontier model. Its output was validated structurally/safety-wise by a
  different-field worker, not for semantic correctness.

## Endurance milestone (2026-11-13)

The fabric endurance campaign reached **1,018.29 real aggregate worker-hours** across ACTUAL runs (1,000 workers
for 3,601.6 s = 995.31 h; 500 workers for 120.6 s = 16.23 h; plus the separately labelled E67-fleet 6.76 h). The
**1,000-hour milestone is reached**; the **10,000-hour target is not**. No virtual clock is used. Worker-hours are
process-alive time (including spawn/enrollment), not model inference or productive output.
