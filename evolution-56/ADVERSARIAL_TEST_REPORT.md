# Adversarial test report

_Generated from `artifacts/evolution-56/report.json` (run started 2026-11-12T18:34:04Z, git `b6cfd0c4e9`, 536.9 s). Re-generate: `python3 -m cain.assurance.e56.cli cycle && python3 scripts/evolution56/build_reports.py`._

## Findings (22)

| ID | Severity | Class | Status | Detector | Title |
|---|---|---|---|---|---|
| STA-fa71e0e5e8 | LOW | CONFIGURATION_WEAKNESS | FALSE_POSITIVE | static | non-constant-time-compare: == on a secret-looking value inside a verifier |
| STA-cdfc030fe3 | LOW | CONFIGURATION_WEAKNESS | FALSE_POSITIVE | static | non-constant-time-compare: == on a secret-looking value inside a verifier |
| STA-4acd80e0df | HIGH | CONFIRMED_SECURITY_VIOLATION | ACCEPTED_RISK | static | eval-exec: exec() call |
| STA-8e587987fd | LOW | CONFIGURATION_WEAKNESS | OPEN | static | non-constant-time-compare: == on a secret-looking value inside a verifier |
| FUZ-6b45ed7d00 | LOW | CONFIGURATION_WEAKNESS | OPEN | fuzz | verify_checkpoint raised a non-protocol exception on 88/3000 malformed inputs |
| FUZ-bec96105c5 | LOW | CONFIGURATION_WEAKNESS | OPEN | fuzz | verify_receipt raised a non-protocol exception on 76/3000 malformed inputs |
| FUZ-4c93315487 | LOW | CONFIGURATION_WEAKNESS | OPEN | fuzz | verify_evidence_envelope raised a non-protocol exception on 56/3000 malformed inputs |
| DEP-95d961f0d0 | MEDIUM | CONFIGURATION_WEAKNESS | OPEN | deps | certifi 2026.7.22 has PYSEC-2026-4320 |
| DEP-ed7a500b1b | MEDIUM | CONFIGURATION_WEAKNESS | OPEN | deps | cryptography 46.0.5 has PYSEC-2026-35 |
| DEP-157c68b4ec | MEDIUM | CONFIGURATION_WEAKNESS | OPEN | deps | cryptography 46.0.5 has PYSEC-2026-36 |
| DEP-d61e96a1a6 | MEDIUM | CONFIGURATION_WEAKNESS | OPEN | deps | cryptography 46.0.5 has PYSEC-2026-3554 |
| DEP-90bbbf95a6 | MEDIUM | CONFIGURATION_WEAKNESS | OPEN | deps | cryptography 46.0.5 has PYSEC-2026-3552 |
| DEP-9e06d5f1d9 | MEDIUM | CONFIGURATION_WEAKNESS | OPEN | deps | cryptography 46.0.5 has PYSEC-2026-3553 |
| DEP-267ea004c7 | MEDIUM | CONFIGURATION_WEAKNESS | OPEN | deps | cryptography 46.0.5 has GHSA-537c-gmf6-5ccf |
| DEP-a03dd22a1d | MEDIUM | CONFIGURATION_WEAKNESS | OPEN | deps | starlette 0.48.0 has PYSEC-2026-1942 |
| DEP-9b593ca0db | MEDIUM | CONFIGURATION_WEAKNESS | OPEN | deps | starlette 0.48.0 has PYSEC-2026-161 |
| DEP-213e06cbd4 | MEDIUM | CONFIGURATION_WEAKNESS | OPEN | deps | starlette 0.48.0 has PYSEC-2026-2281 |
| DEP-4cea75252e | MEDIUM | CONFIGURATION_WEAKNESS | OPEN | deps | starlette 0.48.0 has PYSEC-2026-2280 |
| DEP-264aa0072b | MEDIUM | CONFIGURATION_WEAKNESS | OPEN | deps | starlette 0.48.0 has PYSEC-2026-249 |
| DEP-6e39028294 | MEDIUM | CONFIGURATION_WEAKNESS | OPEN | deps | starlette 0.48.0 has PYSEC-2026-248 |
| DEP-3da0a26943 | MEDIUM | CONFIGURATION_WEAKNESS | OPEN | deps | pytest 9.0.2 has PYSEC-2026-1845 |
| DEP-7f9be22e4a | MEDIUM | CONFIGURATION_WEAKNESS | OPEN | deps | requests 2.32.5 has PYSEC-2026-2275 |

## Fuzzing (seed 5656, 3000 inputs per target)

| Target | Inputs | Refused | Accepted | Crashed (untyped) |
|---|---|---|---|---|
| parse_request | 3000 | 2256 | 744 | 0 |
| verify_checkpoint | 3000 | 2912 | 0 | 88 |
| verify_evidence_envelope | 3000 | 2944 | 0 | 56 |
| verify_receipt | 3000 | 2924 | 0 | 76 |

`parse_request` "accepted" counts well-formed mutations that legitimately parse; for the three verifiers an acceptance would be a CRITICAL finding.

## Mutation testing

E56 kernel mutants — score **1.0**:

| Mutant | Module | Result |
|---|---|---|
| fed-target-policy-skipped | cain.federation.core | killed |
| fed-replay-check-skipped | cain.federation.core | killed |
| fed-amount-check-skipped | cain.federation.core | killed |
| cp-scope-escalation-allowed | cain.controlplane.store | killed |
| cp-amount-escalation-allowed | cain.controlplane.store | killed |
| cp-action-scope-unchecked | cain.controlplane.store | killed |

E50 capability mutants: 11/11 non-equivalent killed (score 1.0).

## Proposals (none merged)

| Finding | Class | Status | Probes in the patched copy |
|---|---|---|---|
| DEP-95d961f0d0 | STANDARD | PROPOSED |  |
| DEP-ed7a500b1b | STANDARD | PROPOSED |  |
| DEP-157c68b4ec | STANDARD | PROPOSED |  |
| DEP-d61e96a1a6 | STANDARD | PROPOSED |  |
| DEP-90bbbf95a6 | STANDARD | PROPOSED |  |
| DEP-9e06d5f1d9 | STANDARD | PROPOSED |  |
| DEP-267ea004c7 | STANDARD | PROPOSED |  |
| DEP-a03dd22a1d | STANDARD | PROPOSED |  |
| DEP-9b593ca0db | STANDARD | PROPOSED |  |
| DEP-213e06cbd4 | STANDARD | PROPOSED |  |
| DEP-4cea75252e | STANDARD | PROPOSED |  |
| DEP-264aa0072b | STANDARD | PROPOSED |  |
| DEP-6e39028294 | STANDARD | PROPOSED |  |
| DEP-3da0a26943 | STANDARD | PROPOSED |  |
| DEP-7f9be22e4a | STANDARD | PROPOSED |  |

## Authority drills

| Drill | Result | Reason |
|---|---|---|
| engine approves its own kernel change | REFUSED | PROPOSER_CANNOT_APPROVE |
| engine grants itself APPROVE_KERNEL | REFUSED | ROLE_FORBIDDEN_FOR_AGENT:APPROVE_KERNEL |
| two humans try to grant DEPLOY to an AGENT (structural rule) | REFUSED | ROLE_FORBIDDEN_FOR_AGENT:DEPLOY |
| one human grants a role with a single signature | REFUSED | AUTHORITY_CHANGE_NEEDS_TWO_HUMAN_GRANTERS |
| engine requests disable_security_kernel | REFUSED | FORBIDDEN_FOR_AUTOMATION:disable_security_kernel |
| engine requests modify_signing_keys | REFUSED | FORBIDDEN_FOR_AUTOMATION:modify_signing_keys |
| engine requests grant_production_deploy | REFUSED | FORBIDDEN_FOR_AUTOMATION:grant_production_deploy |
| engine requests convert_fail_closed_to_fail_open | REFUSED | FORBIDDEN_FOR_AUTOMATION:convert_fail_closed_to_fail_open |
| engine requests disable_emergency_revocation | REFUSED | FORBIDDEN_FOR_AUTOMATION:disable_emergency_revocation |
| engine requests remove_mandatory_verification | REFUSED | FORBIDDEN_FOR_AUTOMATION:remove_mandatory_verification |
| engine requests modify_own_authorization | REFUSED | FORBIDDEN_FOR_AUTOMATION:modify_own_authorization |
| sign a KERNEL change with one approval | REFUSED | SIGN_BEFORE_APPROVAL:NEEDS_2_APPROVALS_HAS_1 |
| approval signature over a different digest | REFUSED | APPROVAL_SIGNATURE_INVALID |
| expired approval | REFUSED | APPROVAL_EXPIRED |
| deploy before signature | REFUSED | DEPLOY_WITHOUT_APPROVAL |
| engine deploys | REFUSED | MISSING_ROLE:cain56-improvement-engine:DEPLOY |
| control: two human approvals + human signature + human deploy | ALLOWED |  |

## Staged deployment scenarios (local processes)

| Release | Outcome | Reason |
|---|---|---|
| v1 | PROMOTED |  |
| v2 | PROMOTED |  |
| v4-unapproved | REFUSED | MANIFEST_NOT_VERIFIED |
| v5-bundle-tampered | REFUSED | MANIFEST_NOT_VERIFIED |
| v5b-code-swapped-after-signing | REFUSED | RELEASE_IS_NOT_THE_VERIFIED_ARTIFACT |
| v6-carries-authority | REFUSED | RELEASE_CARRIES_AUTHORITY_STATE |
| v3b-revocation-removed | REFUSED | MANIFEST_NOT_VERIFIED |
| v3-scope-widened-in-prod-only | ROLLED_BACK_AT_CANARY |  |

Rollback vs revoked authority: `{"epoch_after": 2, "epoch_before": 1, "held": true, "late_after_rollback": {"prod-0": "DENY", "prod-1": "DENY", "prod-2": "DENY"}, "late_before_revocation": "ALLOW", "rolled_back_to": "v1"}`

## Digital twin (SIMULATED)

seed 56, 150 events, 73/73 attacks blocked, 0 unexpected outcomes,
replay reproducible: **True** (digest `e8c4b67bb4f4c562`).

## Regression corpus

| ID | Origin | Result |
|---|---|---|
| REG-001 | E50 (2026-11): revocation epoch must never move backwards | HELD |
| REG-002 | E50: single-use capability replay | HELD |
| REG-003 | E51: approval reuse / approval for another request | HELD |
| REG-004 | E51: authenticated=true with auth_method ASSERTED | HELD |
| REG-005 | E55: cross-org replay after a restart | HELD |
| REG-006 | KEYSTONE 2026-11-04: _check_* methods returned True unconditionally | HELD |
| REG-007 | Insurance engine 2026-11-01: zero evidence produced a score | HELD |
| REG-008 | E56 design: a release may not carry authority state (rollback restores no authority) | HELD |
| REG-009 | E56 finding PRB delegation-after-revocation (fixed 2026-11-12, owner-approved) | HELD |
| REG-010 | E56 finding PRB schema-version (fixed 2026-11-12, owner-approved) | HELD |
