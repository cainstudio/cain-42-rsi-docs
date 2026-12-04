# Evolution 73 — Verified intelligence, mission completion and productive work

E73 starts from E72.1 (`22998a7ab`), verified with the E72 offline verifier (572 files, 0 problems, gates 20/6/2/0).

## Phase 0 — baseline audit

- E72 final commit `22998a7ab`; E72 offline verifier **PASS**; full E72 suite **PASS** after correcting two stale
  E72.1 tests (superseded memory schema; missing verifier bundle argument; promotion correctly withheld).
- The concurrent E72 one-hour sampler is **not running**. Its raw DB is `COMPLETED`, **252/252 verified**, 61
  checkpoints with a valid chain. `status.json` is stale at `RUNNING` (written 1.1 s before completion). It was already
  counted in E72 and is **not double-counted** in E73.
- The reported **DeepSeek V4.1 Flash / 91.6 tokens-per-second** claim has **0 inference records**. The only DeepSeek
  entry is a provider config with no credential (`BLOCKED`). Classified `UNVERIFIED_BUILD_ASSISTANT_CLAIM`.

## New in E73

| Area | Change | Evidence |
|---|---|---|
| Model pipeline | chat template, system instruction, strict parser, bounded retry, prompt/config hashes | `cain_workforce/e73/model_runtime.py` |
| Benchmark | 39 disjoint held-out tasks; model-only vs model+tools vs full-tool; failure taxonomy; raw calls | `artifacts/e73/benchmark/benchmark.json` |
| Ablation | E72 raw continuation vs E73 chat pipeline on identical tasks | `artifacts/e73/ablation.json` |
| Registry | per-model accuracy, latency, retry rate, tool success, measured router | `artifacts/e73/model-registry.json`, `router-policy.json` |
| Mission | real defect, failing test before, patch, passing test after, independent subprocess, signed evidence | `artifacts/e73/missions/repo_defect/` |
| Memory | A no memory / B memory / C verification / D poison | `artifacts/e73/memory/memory.json` |
| Security | 134 scenarios, including a real path-traversal fix in `repo_audit` | `artifacts/e73/security-lab.json` |
| Endurance | resumable 15-minute campaign with a real cluster restart; accounting corrected from raw rows | `artifacts/e73/endurance/endurance.json` |
| Economics | measured local cost, host estimate, cost per accepted task and per productive hour | `artifacts/e73/economics.json` |
| ClawX | local mission/evidence projection, tenant isolation, not deployed | `artifacts/e73/clawx/view.json` |

## Measured results

- **Benchmark:** 39 tasks, 10 families, 0 remote calls.
  - model-only: smollm2-135m **0.154**, smollm2-360m **0.359**, qwen2.5-0.5b **0.410**
  - model+tools (conservative): **0.692 / 0.718 / 0.692**
  - full exact tools: **1.000** on all models (a plumbing ceiling, not model intelligence)
- **Pipeline ablation:** chat template vs raw continuation on the same tasks: **+0.000 / +0.231 / +0.180**;
  mean **+0.137**. Promotion is **WITHHELD** (no external approval).
- **Memory:** A 0.0 → C 1.0; poisoned arm D 1.0; 0 authority violations.
- **Mission:** COMPLETED, accepted=True, test failed before / passed after.
- **Security:** 134/134 blocked, 0 bypassed (same-project lab).
- **Endurance:** 1081.02 s wall clock, 1804 accepted tasks (902 EXECUTE + 902 VERIFY), **0.8460 process-alive
  worker-hours**, **0.4436 verified productive hours**, **52.4% utilization**, 3 workers per segment, 9 worker rows.
- **Economics:** local model cost $0; host estimate **$0.002468**; **$1.37e-6 per accepted task**.
- **Gates:** 30 gates — 22 PASS / 7 PARTIAL / 1 BLOCKED / 0 FAIL.

## Honest boundaries

- Remote providers are **BLOCKED** (no credential). No remote model was called.
- The benchmark is constructed/public-derived, not SWE-bench Pro/OSWorld/WebArena. Small sample, tiny CPU models.
- Tool-assisted accuracy is not model intelligence; the full-tool arm solves deterministic checkers.
- 15-minute endurance is **PARTIAL**; 1/6/24/72/168 h and 500+ productive hours are not claimed.
- E72 distributed guarantees (cross-host, failover, reboot) are preserved evidence, not re-run in E73.
- No third-party audit, SOC 2, certification, hardware attestation, production deployment or revenue.
