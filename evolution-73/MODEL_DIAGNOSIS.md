# E73 model failure diagnosis

E72's benchmark scored SmolLM2-135M and 360M at 0.000 exact accuracy and Qwen2.5-0.5B at 0.125. E73 inspected the
raw outputs before changing anything.

## Taxonomy and examples

| Class | Example | Cause |
|---|---|---|
| FORMAT_OR_VERBOSITY | E72 Qwen: `To determine the percentage chance that a baby wearing a bow is wearing purple, we need to follow these steps:` | E72 used a raw `prompt + "Answer:"` continuation, not the instruct chat template; parser took the first line |
| WRONG_ANSWER | E72 Qwen: `80 feet` where `410` was expected | model attempted the word problem and produced a plausible but wrong quantity |
| ARITHMETIC_OR_REASONING_ERROR | E73 SmolLM2-135M: `41 * 14 - 5 = 41 * 14 - 5`; E73 Qwen: `609` for `569` | 135M–0.5B CPU models do not reliably perform multi-step arithmetic |
| REASONING_INVERSION | E73 Qwen: `Aster` when the shortest of a transitivity chain was `Cobalt` | relation direction not tracked |
| NO_NUMBER | output contains no numeric token | parser cannot recover an answer |
| PLANNING_ORDER_ERROR | invalid dependency order | no topological reasoning |

## What E73 changed

1. Applied each model's chat template and a system instruction that forbids explanations.
2. Parsed by task type (last number for numeric, final token for exact answers, order parser for planning).
3. Added one bounded retry with a stricter instruction when the parse was empty.
4. Used deterministic tools for operations that can be executed and checked exactly (code AST lookup, data
   statistics, extraction, planning, memory supersession, security patterns, log classification).
5. Kept a model-only arm so the improvement is measured, not asserted.

## What did not improve

The tiny models still fail arithmetic and transitive logic even with a clean format. The system improvement is the
architecture: **use tools for exact operations and models for interpretation**, not "make the model bigger on paper".
