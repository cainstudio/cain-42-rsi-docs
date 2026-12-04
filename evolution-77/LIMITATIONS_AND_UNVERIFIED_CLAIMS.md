# Evolution 77 — Limitations and Unverified Claims

| Item | Status | Evidence |
|---|---|---|
| Cloud model calls | **BLOCKED** | No `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `GEMINI_API_KEY` or `HF_TOKEN`. |
| Local model | **PASS (LOCAL)** | HuggingFaceTB/SmolLM2-135M-Instruct, 32 output tokens, 17938.981 ms. |
| Hardware microVM | **BLOCKED** | No `/dev/kvm`; gVisor/Kata/Firecracker binaries absent. |
| Cross-host task execution | **NOT RUN** | SSH reachability only. |
| 1,000 OS agents | **BLOCKED** | 1,000 records only; 8 concurrent threads actually exercised. |
| 1h/6h/24h/72h/168h endurance | **BLOCKED** | One real 60-second campaign. The claimed E76 1h artifact does not exist. |
| Public memory benchmarks | **NOT RUN** | Internal micro-tests; no LoCoMo/LongMemEval/MemoryAgentBench/AMA-Bench run. |
| ClawX deployment | **NOT DEPLOYED** | Local authenticated backend only. |
| Off-host anchor | **PARTIAL** | Mutable file on a development replica; 0 witness cosignatures. |
| Third-party audit / SOC 2 | **NONE** | No audit report exists. |
| Evidence key | **SELF-GENERATED** | Not pinned out of band. |
| Agentic75 transfer | **NOT RE-MEASURED** | E77 reports 0 new transfer results. |

## Wording rules applied
No "court-admissible", "notarized" for the vendor-operated cluster, "independently verified" for
our own tests, "production-ready", "SLSA Level 3", "hardware-attested", "SOC 2 certified" or
"EU AI Act compliant".
