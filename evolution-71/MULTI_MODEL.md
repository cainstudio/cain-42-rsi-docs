# Real Multi-Model Intelligence

Three real local open-weight models were executed through `TransformersProvider` on CPU (no network, no key):

| Model | Params | Calls | Mean latency | Mean quality |
|---|---|---|---|---|
| SmolLM2-135M-Instruct | 135M | 6 | 4.887 s | 0.694 |
| SmolLM2-360M-Instruct | 362M | 6 | 4.186 s | **0.917** |
| Qwen2.5-0.5B-Instruct | 494M | 6 | **2.829 s** | 0.667 |

18 real inference calls. Classification: `REAL_LOCAL_MODEL`. Quality is keyword coverage on fixed prompts, not a
general capability score. The registry chose Qwen for the measured quality/latency score; the 360M model was the
highest quality. Routing is measured, not assumed. Remote providers remain BLOCKED.
