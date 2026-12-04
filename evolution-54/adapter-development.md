# Adapter development

Implement `GovernanceAdapter`: `capabilities()`, `normalize(raw, identity)`, plus the inherited
lifecycle. Normalize to `GovernanceRequest`; never execute directly. Declare bypass paths and
`live_framework_tested` honestly. Run `cain.governance.conformance.run_all()`.
