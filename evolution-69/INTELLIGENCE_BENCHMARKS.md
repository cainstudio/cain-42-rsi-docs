# Intelligence Benchmarks — E68 vs E69

Identical 60 cases, real E68 workers, deterministic operations, no model calls in this suite:

| Mode | Accuracy | Correct | False accepts | Tasks | Wall |
|---|---|---|---|---|---|
| E68 baseline (correlated recompute) | 33.3% | 20/60 | 40 | 120 | 2.56 s |
| E69 adversarial | 100% | 60/60 | 0 | 240 | 2.04 s |
| E69 adaptive | 100% | 60/60 | 0 | 180 | 1.68 s |

Cases: 20 simple (all checks pass), 20 correlated-error (first check passes, later fails), 20 memory-update
(stale value superseded). Wilson 95% CI: E68 [0.225, 0.461]; E69 [0.940, 1.000].

Adaptive orchestration used **180 tasks instead of 240** for the same 100% accuracy, by choosing single+recompute
for simple cases. Cost per correct: E68 6.0 tasks; E69 adaptive 3.0; E69 adversarial 4.0.

**Honest scope:** synthetic deterministic suite, not general intelligence; no external benchmark; the memory
advantage is a designed update scenario. Evidence bundles: `artifacts/e69/evidence-*`.
