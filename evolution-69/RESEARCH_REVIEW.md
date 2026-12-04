# Evolution 69 — Research Review

Verified on 2026-11-13. These are engineering references, not marketing claims.

| Source | Date | Contribution | Limitation | E69 decision |
|---|---|---|---|---|
| Microsoft **Agensh** (`github.com/microsoft/Agensh`, arXiv 2609.26781) | Oct 2026 | Self-organized claiming, shared workspace, asynchronous verification; reports 1,024 agents on ProgramBench-style tasks | Uses frontier models and a six-hour budget; results are task-specific | **Adopted** bounded discovery/claiming/leases; did **not** reproduce 1,024 agents or claim its gains |
| Google Research **VeriHarness** (`github.com/google-research/veriharness`, arXiv 2610.00972) | Oct 2026 | Disagreement resolver + consensus challenger + evidence-backed revision; +6.2/+6.4 points over single rollout on five benchmarks | Uses the generator's own model as verifier and benchmark-specific graders; not a proof of correctness | **Adopted** role separation, explicit verification basis, counterexample and auditor paths; no LLM-judge copy |
| **MINTEval / LongMINT** (arXiv 2605.18565) | May 2026 | 15.6k QA pairs, 138.8k average context, interference/updates; systems average 27.9% | Full dataset not reproduced here | **Adopted** update/temporal/contradiction/provenance evaluation; built a small synthetic suite, clearly labelled |
| **MAS-Orchestra** (arXiv 2601.14652) | Jan 2026 | MAS gains depend on task structure, verification and coordination; holistic orchestration | Training-time RL; not reproduced | **Adopted** smallest-effective-team policy and cost accounting; no RL training |
| **LAMaS** (arXiv 2607.13359) | Jul 2026 | Claims >50% latency reduction | **Withdrawn by the author; no PDF** | **Rejected** its numeric claim; only generic redundancy elimination was implemented and measured locally |
| **Agent Memory: Characterization** (arXiv 2606.06448) | Jun 2026 | Systems taxonomy; cost shifts between construction, retrieval and generation | Characterization, not a new memory design | **Adopted** latency/storage measurement for AETHER-33 |
| **Jamjet** | 2026 | Durable execution/replay for agent workflows | Not inspected in depth | **Deferred**; E68 already has durable missions/leases |
| Hacker News discussions | 2026 | Long-horizon reliability, context/memory bottlenecks, verification needs environmental evidence | Opinion, not reproducible evidence | Used as qualitative guidance only |

## What was not copied

No external source code, prompts, datasets or benchmark answers were copied. E69 uses its own modules, tests and
synthetic cases. Claims from external papers are not presented as CAIN results.
