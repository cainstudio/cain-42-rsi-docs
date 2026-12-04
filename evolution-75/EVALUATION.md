# Evaluation

| Set | E74 | Model-only | E75 |
|---|---|---|---|
| Held-out 8 | 0.0 | 0.125 | 1.0 |
| Frontier 4 | — | — | 0.25 |

Ablations: no-planning **0.875**; no-memory prior **1.0**. The naive operator prior is negative: **7/8** vs **8/8**, with more attempts; it is rejected as a default. Memory succeeds through the skill macro, not operator reordering.

The 8/8 result is bounded simple-function repair. It is not SWE-bench, OSWorld, WebArena or general intelligence.
