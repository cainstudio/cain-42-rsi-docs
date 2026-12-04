# Generalization Engine

The engine receives an unfamiliar module and its failing tests. It does not receive the expected patch.

1. Execute the module and each assertion with a hard timeout.
2. Parse the AST and generate generic edits: binary/comparison operator swaps, numeric neighbours, string/collection wrappers, deduplication, split arguments, case normalization, argument guards.
3. Score each candidate by passed assertions; beam-search compositions up to depth 3.
4. Stop on full pass or when the attempt/time budget is exhausted.
5. Return the source and edit trace; the patch is still subject to a governed write and an independent verifier.

Result on the private held-out set: **8/8**. Frontier set outside the grammar: **1/4**. The engine is a repair search, not a general programmer.
