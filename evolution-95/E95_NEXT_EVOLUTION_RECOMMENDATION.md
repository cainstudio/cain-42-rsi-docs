# E95 — next evolution recommendation

The measured bottleneck is **branch coverage**, not the composition operator: two large nested
composition families fail because the validated action library does not contain their branches.

Recommend **E96: library coverage and nested composition with an independently held-out atom pool**.

1. Expand the validated action library from 3 to N atoms per domain, with provenance.
2. Add a branch-inventory hypothesis that proposes missing branches from failures.
3. Freeze a new atom pool that the candidate generator never sees; test nested compositions.
4. Require an external reviewer to re-run one family from a clean checkout.
5. Keep the governance plane immutable; keep the same verifier and red team.

Do not add more agents, tools or prompts before this experiment. If branch coverage does not close
the gap, the next bottleneck is the DSL's expressiveness, not the harness.
