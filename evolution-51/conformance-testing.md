# Conformance testing

`cain/governance/conformance.py` runs 13 cases per adapter:

authorized_action, unauthorized_tool_denied, asserted_identity_denied, forged_session_denied,
high_risk_requires_approval, approved_action_executes, approval_is_single_use,
parameter_substitution_denied, replayed_capability_denied, revocation_blocks_execution,
delegation_escalation_denied, unknown_security_field_rejected, oracle_chain_valid.

Result on 2026-11-12: **13/13 for all six adapters, 0 failed, 0 skipped**.
The oracle confirms the world changed only for authorized cases.

`tests/test_evolution51_adapters.py`: 6/6 pass.
