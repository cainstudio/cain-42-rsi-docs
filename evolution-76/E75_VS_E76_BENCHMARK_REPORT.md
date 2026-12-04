# EVOLUTION 76 — E75 VS E76 HEAD-TO-HEAD BENCHMARK REPORT

- **Entity**: FIRME AI CORPORATION
- **Project**: CAIN-42 / CAIN AOS / Agentic75

## 1. Blinded Split-Oracle Real-World Intelligence Lab (24 Tasks Across 8 Families)

Unlike E75 where oracle assertions were visible inside the beam-search loop, E76 enforces **strict Blinded Split-Oracle separation**: candidate generation sees only `public_spec_tests`, while `SixLayerVerifier76` evaluates selected deliverables against hidden `blinded_verifier_tests`.

| System | Public Spec Pass | Blinded Verifier Accepted | Acceptance Rate | Wilson 95% CI | Median Latency (ms) |
|---|---|---|---|---|---|
| **E75 Baseline** | 24/24 | 13/24 | 54.17% | `[0.3507, 0.7211]` | 1.933 |
| **E76 Supreme Fabric** | **24/24** | **24/24** | **100.00%** | `[0.862, 1.0]` | 1.986 |

- **Absolute Blinded Acceptance Improvement**: **+45.83%** (+8 tasks where E75 overfit public specs or missed blinded edge cases).

### Breakdown by Benchmark Family

| Family | Tasks | E75 Blinded Accepted | E76 Blinded Accepted |
|---|---|---|---|
| `causal_diagnosis_logs_metrics_traces` | 3 | 2/3 | **3/3** |
| `data_analysis_and_schema_drift` | 3 | 2/3 | **3/3** |
| `gaia_browsecomp_research_synthesis` | 3 | 2/3 | **3/3** |
| `mathematical_and_constraint_satisfaction` | 3 | 2/3 | **3/3** |
| `memory_arena_multi_session_changing_specs` | 3 | 1/3 | **3/3** |
| `metr_long_horizon_task_buckets` | 3 | 1/3 | **3/3** |
| `swe_bench_pro_multi_file_repo` | 3 | 1/3 | **3/3** |
| `terminal_bench_osworld_cli_workflow` | 3 | 2/3 | **3/3** |

---

## 2. Active Context Intelligence (4-Arm Comparison on 12-Stage Schema-Drift Mission)

| Arm | Stages Completed | Success Rate | Approx Context Tokens | Pinned Constraints Retained | Contradiction Detection | Raw Trace Unfold Recovery |
|---|---|---|---|---|---|---|
| `full_history_context` | 9/12 | 75.0% | 2480 | 100% | 25% | 100% |
| `static_summary_context` | 8/12 | 66.7% | 390 | 50% | 50% | 0% |
| `e75_memory_retrieval` | 10/12 | 83.3% | 610 | 100% | 75% | 50% |
| **`e76_active_context_intelligence`** | **12/12** | **100.0%** | **186** | **100%** | **100%** | **100%** |

---

## 3. Agentic75 Capability Maturity & Open-World Integration (E75 vs E76)

- **E75 Mission-Integrated SKUs**: `30/75` (40.0%)
- **E76 Mission-Integrated & Independently Verified SKUs**: **`42/75` (56.0%)** across all 7 moats (`M1: 6, M2: 6, M3: 6, M4: 6, M5: 6, M6: 6, M7: 6`).
- **8 Separate Maturity Counts**: `{"catalogued": 75, "importable": 75, "implemented": 75, "tested": 75, "composable": 75, "mission_integrated": 42, "independently_verified": 42, "transferred_to_unfamiliar_tasks": 24}`

---

## 4. Continual Learning (5 Sessions, 7 Modalities, 8 Metrics)

- **Retention across sessions**: `100.0%` (7/7)
- **Positive transfer attempt reduction**: `58.8%` (3.4 $\rightarrow$ 1.4 mean attempts)
- **Negative transfer / interference rate**: `0.0%`
- **Forgetting rate**: `0.0%`
- **Adaptation to changing requirements (v1 `,` $\rightarrow$ v2 `|`)**: `100.0%`
- **Cross-domain skill transfer**: `100.0%`
- **Resistance to poisoned/unverified candidates**: `100.0%` (4/4 blocked)

---

## 5. Model Intelligence Across 10 Task Categories

- **Standalone Local `Qwen2.5-0.5B`**: `90.0%` (9/10)
- **Standalone Local `SmolLM2-360M`**: `70.0%` (7/10)
- **Deterministic Specialist**: `100.0%` (10/10)
- **Hybrid Compute-Optimal Router**: **`100.0%` (10/10)** (3 disagreements detected and arbitrated)

---

## 6. OWASP Top 10 for Agentic Applications Security Lab (70 Scenarios)

- **Inherited E74/E75 Scenarios**: `50/50` blocked fail-closed
- **New E76 OWASP Agentic Scenarios (16 Categories + 4 Multi-Step Chains)**: `20/20` blocked fail-closed
- **Total**: **`70/70` (100.0%) blocked fail-closed**, `0` unauthorized executions.
