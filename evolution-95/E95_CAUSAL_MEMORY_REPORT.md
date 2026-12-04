# E95 — causal memory

**Status: PARTIAL.** The engine records which validated actions were used in a family and whether
that family passed. It does not run an intervention that isolates the action's causal effect.

What exists:
- provenance for every macro (source family, validation split, size);
- downstream outcome rows (`memory_revision.json`);
- asymmetric confidence update and quarantine;
- an unresolved-contradiction flag for same-shape, different-action trusted records.

What is missing:
- a controlled ablation of one macro at a time;
- a counterfactual baseline for each reuse;
- an external judge of causal attribution.

The honest finding: pruning did not reduce held-out composition (79/90),
but the experiment cannot attribute that to a specific macro's causal contribution.
