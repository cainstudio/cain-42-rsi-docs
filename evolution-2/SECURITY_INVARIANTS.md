# PROJECT SOVEREIGN: CAIN-42 EVOLUTION 2 SECURITY INVARIANTS

Scope: Evolution 2 five-module security path:
`AGENT PROPOSES → CAIN VERIFIES AND DECIDES → MCPGATE ENFORCES → SYSTEM EXECUTES → SIGNED EVIDENCE RECORDS`

| # | Formal Invariant | Module / Enforcement Point | Test Verification | Status |
|---|---|---|---|---|
| **I1** | $\neg\exists\text{ execution without valid permit}$ | `cain_action_envelope.ActionEnvelopeGate.evaluate_and_consume` | `test_adversarial_12_no_valid_permit_no_execution` | **IMPLEMENTED AND TESTED** |
| **I2** | $\neg\exists\text{ execution with forged/unpinned signature}$ | `cain_crypto_identity.ActionPermit.verify_signature` | `test_adversarial_3_forged_signature_rejected` | **IMPLEMENTED AND TESTED** |
| **I3** | $\neg\exists\text{ execution from revoked or suspended identity}$ | `cain_crypto_identity.CryptoIdentityRecord.is_valid` | `test_adversarial_3_key_rotation_and_revocation` | **IMPLEMENTED AND TESTED** |
| **I4** | $\neg\exists\text{ execution with expired or premature permit}$ | `cain_action_envelope.ActionEnvelopeGate` | `test_adversarial_2_expired_permit_rejected` | **IMPLEMENTED AND TESTED** |
| **I5** | $\neg\exists\text{ execution where bound digest} \neq \text{called digest}$ | `ActionEnvelopeGate.evaluate_and_consume` | `test_adversarial_1_modified_action_rejected` | **IMPLEMENTED AND TESTED** |
| **I6** | $\neg\exists\text{ execution outside authorized resource/scope}$ | `ActionEnvelopeGate.evaluate_and_consume` | `test_adversarial_1_modified_action_rejected` | **IMPLEMENTED AND TESTED** |
| **I7** | $\neg\exists\text{ permit replay (single-use nonce guarantee)}$ | `ActionEnvelopeGate._consumed_nonces` | `test_adversarial_2_replay_rejected` | **IMPLEMENTED AND TESTED** |
| **I8** | $\neg\exists\text{ execution when solver status } \neq \text{PROVED}$ | `ActionEnvelopeGate.solver_status == "PROVED"` | `test_adversarial_7_solver_unknown_fails_closed` | **IMPLEMENTED AND TESTED** |
| **I9** | $\neg\exists\text{ execution under contradictory/ambiguous policy}$ | `cain_policy_compiler.detect_conflicts` | `test_adversarial_5_policy_conflict_rejected` | **IMPLEMENTED AND TESTED** |
| **I10** | $\neg\exists\text{ execution from untrusted natural language draft}$ | `cain_policy_compiler.draft_from_natural_language` | `test_adversarial_5_natural_language_draft_untrusted` | **IMPLEMENTED AND TESTED** |
| **I11** | $\neg\exists\text{ context reduction that drops deny or approval rules}$ | `cain_policy_compiler.SemanticContextReducer` | `test_adversarial_6_context_compression_preserves_deny` | **IMPLEMENTED AND TESTED** |
| **I12** | $\neg\exists\text{ concurrent multi-use permit consumption (anti-TOCTOU)}$ | `ActionEnvelopeGate` threading lock & atomic nonce claim | `test_adversarial_8_concurrent_permit_consumption_exactly_once` | **IMPLEMENTED AND TESTED** |
| **I13** | $\neg\exists\text{ tool execution during heap or allocation burst}$ | `cain_heap_firewall.CainHeapFirewall` | `test_adversarial_9_heap_firewall_burst_and_quarantine` | **IMPLEMENTED AND TESTED** |
| **I14** | $\neg\exists\text{ stale authorization survival across view failover}$ | `cain_failover_daemon.CainFailoverDaemon` | `test_adversarial_10_failover_view_change_invalidates_stale_authorizations` | **IMPLEMENTED AND TESTED** |
| **I15** | $\neg\exists\text{ desktop action execution when active window shifts}$ | `cain_desktop_bridge.CainDesktopGovernanceBridge` | `test_adversarial_11_desktop_target_toctou_detected` | **IMPLEMENTED AND TESTED** |
