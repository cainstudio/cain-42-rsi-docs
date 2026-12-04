# Governed Self-Improvement

`ExperimentRegistry` is append-only and hash-chained. Lifecycle: propose → measure on held-out tasks → require an
external approver → promote. It refuses protected targets (authorization, trust roots, default-deny, evidence
verifier, security boundary, human approval, ticket format, grant attenuation), refuses promotion without an
approver, requires held-out tasks, and refuses an evaluator whose source hash changed.

Measured: hypothesis "cross-field challenger improves false-accept detection", baseline 0.2, candidate 0.8,
delta **+0.6**, status MEASURED, promoted by `operator:test`, history verifies. The agent cannot self-promote and
cannot modify its own evaluation criteria.
