# Evolution 73 — Final Audit

Branch `evolution-73`, HEAD `83c682d91559db07af9ed7ceeaffd0ab926ee9c7`.

## Grades

| Area | Grade |
|---|---|
| intelligence capability | D+ model-only, C+ with tools (tiny CPU models; 39 held-out tasks, mean pipeline delta +0.1368) |
| mission completion | C+ (1 E73 mission independently accepted; 5 E72 missions preserved) |
| distributed reliability | B- (E72 cross-host/failover/reboot preserved; not re-run in E73) |
| security | B- (134/134 same-project scenarios; real path-traversal and production livelock fixes; no third-party audit) |
| productivity | D (15-minute campaign, 0.4436 verified productive hours, 52.4% utilization) |
| economics | D (estimate only; local models $0; no revenue) |
| evidence quality | B (offline verifier recomputes benchmark/memory/security/endurance from raw rows; self-generated key) |
| commercial readiness | F (no customers, no deployed product, no revenue) |

## Measured results

- Benchmark: 39 held-out tasks; models qwen2.5-0.5b, smollm2-135m, smollm2-360m; 0 remote calls.
- Model-only: qwen2.5-0.5b 0.4103, smollm2-135m 0.1538, smollm2-360m 0.359
- Model+tools: qwen2.5-0.5b 0.6923, smollm2-135m 0.6923, smollm2-360m 0.7179
- Tools-only (conservative): 0.6923; tools-only (full exact): 1.0
- Pipeline ablation: mean delta +0.1368 (E73 chat template vs E72 continuation, identical tasks).
- Mission: COMPLETED, accepted=True.
- Memory: A 0.0 -> C 1.0.
- Security: 134/134 blocked.
- Endurance: 1081.02 s, accepted 1804, productive 0.4436 h, process-alive 0.846 h.
- Gates: {'BLOCKED': 1, 'FAIL': 0, 'PARTIAL': 6, 'PASS': 23}.
- Replica: True (head 83c682d91559db07af9ed7ceeaffd0ab926ee9c7).

## 19 questions

**1 what can e73 do.** Diagnose E72's model failures; run chat-templated local inference with strict parsing; route exact operations to deterministic tools; complete and independently accept a repository mission; measure memory A/B/C/D; run 134 security scenarios; correct its own endurance accounting; and emit an offline bundle that recomputes the headline metrics.

**2 useful deliverables.** A real defect diagnosed, patched and proven with a failing-before/passing-after test; repository audits; a 39-task capability benchmark; two production defects found and fixed during this evolution (path traversal, homepage renderer livelock).

**3 missions.** 1 E73 mission completed and independently accepted; E72's 5 accepted missions preserved.

**4 independently accepted.** 1

**5 best model.** smollm2-360m on model+tools; qwen2.5-0.5b on model-only.

**6 benchmark sample.** 39

**7 exact success.** {'qwen2.5-0.5b': {'model_only': 0.4103, 'model_plus_tools': 0.6923, 'model_plus_tools_full': 1.0}, 'smollm2-135m': {'model_only': 0.1538, 'model_plus_tools': 0.6923, 'model_plus_tools_full': 1.0}, 'smollm2-360m': {'model_only': 0.359, 'model_plus_tools': 0.7179, 'model_plus_tools_full': 1.0}}

**8 tools improved.** YES on every model: model+tools beats model-only on the identical tasks.

**9 memory improved.** YES: C (1.0) over A (0.0); poisoned arm D resisted.

**10 self improvement.** MEASURED pipeline gain, mean delta +0.1368 on identical tasks; promotion WITHHELD (no external approval).

**11 verified productive hours.** 0.4436

**12 process alive hours.** 0.846

**13 throughput.** 6007.66

**14 cost per accepted.** 1.37e-06

**15 e72 guarantees.** Preserved and not re-run; E72 evidence verifies and the full E72 suite passes.

**16 security failures found.** Path traversal in repo_audit (fixed); homepage infinite MutationObserver loop and unclosed hero section (fixed in production). No authority-boundary bypass observed.

**17 partial.** ['benchmark breadth', 'self-improvement (promotion withheld)', 'endurance length', 'ClawX local only', 'MCPGate integration']

**18 blocked.** ['remote providers (no credential)', '6/24/72/168 h campaigns', 'third-party audit', '10,000 productive hours']

**19 next bottleneck.** Reliable long-duration execution with a capable model or a stronger tool ensemble; the 15-minute campaign is not multi-day endurance.


## Phase 0 findings

- E72 sampler: completed=True; decision: COMPLETED and already counted in E72; status.json is stale and must not be double-counted
- DeepSeek claim: UNVERIFIED_BUILD_ASSISTANT_CLAIM; inference records=0

## Not claimed

- no remote model call; remote providers BLOCKED (no credential)
- the DeepSeek V4.1 Flash / 91.6 tokens-per-second claim is UNVERIFIED: 0 inference records, config only
- the E72 sampler completed and was already counted in E72; its status.json was stale, not a second run
- endurance process-alive hours were corrected from raw rows (2.2975 h was not reproducible)
- tool-assisted accuracy is not model intelligence
- no third-party audit, SOC 2, certification or hardware attestation
- no production deployment, no customers, no revenue, no 10,000-hour claim
- single PostgreSQL primary; E72 distributed guarantees not re-run in E73
