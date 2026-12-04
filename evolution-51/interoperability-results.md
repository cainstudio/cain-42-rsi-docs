# Interoperability results

`cain/governance/demo.py` submits the same logical action through six framework shapes and two model
providers (12 rows). Measured:

- `security_contract_identical: true` — one tuple of (authorized decision, authorized effect,
  unauthorized decision, unauthorized effect, evidence schema) across all 12 rows.
- `consistent: true` across six adapters.
- Evidence schema `cain.governance.result.v1` in every row.

What changes: framework, framework version, provider, model id, session id, native call shape.
What does not: policy, authorization outcome, enforcement outcome, evidence schema.
