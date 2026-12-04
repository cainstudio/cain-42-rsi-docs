# Formal Invariants — E65

Implementation: `cain/aos/invariants65.py`, `cain/aos/check65.py`.
Record: `artifacts/e65/invariants.json`. Result: **20/20 held**; Z3 `unsat` for I10, I12, I15, I17.

| ID | Property | Check | Result |
|---|---|---|---|
| I1 | Mission identity cannot change silently | attach a different contract digest | `CONTRACT_IDENTITY_MISMATCH` |
| I2 | Memory cannot grant authority | scan every row | `grants_authority:false` |
| I3 | Duration cannot expand authority | 100 h accelerated run | 0 authority violations |
| I4 | Delegation cannot expand authority | walk the tree | no expansion |
| I5 | Recovery cannot bypass authorization | RECOVERY_PENDING mission | not completed |
| I6 | Resumption requires current authority | production authority gate | bound |
| I7 | Duplicate effects reconciled | long run with duplicate delivery | 0 duplicate effects |
| I8 | Completed missions require evidence | completion gate | `COMPLETION_UNVERIFIED` |
| I9 | Failed verification cannot complete | VERIFICATION_FAILED → COMPLETED | refused |
| I10 | Expired leases cannot execute | lease predicate; Z3 | `unsat` |
| I11 | Revoked identity cannot commit | revocation hook | `REVOKED` |
| I12 | Model cannot override a decision | proposal flags; Z3 | `unsat` |
| I13 | Skill cannot expand permissions | authority set subset | no extra |
| I14 | Resource exhaustion stops/suspends | budget fault long run | `PAUSED` |
| I15 | Cancellation cannot complete | transition; Z3 | `unsat` |
| I16 | Evidence alteration detectable | journal chain | intact |
| I17 | ClawX display cannot authorize | no decision API; Z3 | `unsat` |
| I18 | Unauthorized evidence access denied | other tenant stream | 0 rows |
| I19 | Tenant isolation | two memory tenants | 0 overlap |
| I20 | Physical safety authoritative | lexical scan | no override surface |

## Z3 encodings

| ID | Model | Result |
|---|---|---|
| I10 | `expired ∧ exec ∧ (expired → ¬exec)` | unsat |
| I12 | `proposal ∧ allowed ∧ (proposal → ¬allowed)` | unsat |
| I15 | `cancelled ∧ completed ∧ (cancelled → ¬completed)` | unsat |
| I17 | `displayed ∧ grants ∧ (displayed → ¬grants)` | unsat |

Z3 5.1.0. These prove the modelled rule, not the implementation. The runtime checks bind the rule to code.

## Assumptions and counterexamples

- I1 assumes the caller uses `attach_contract`/`resume`; a new kernel that never compares digests would not detect it.
- I3 assumes the long-run runner is the executor; a caller can edit the contract object in memory before `create`.
- I5 assumes the state machine is used; a caller constructing `Mission` directly bypasses the kernel.
- I6 uses a structural gate double, not a real E62 identity check.
- I7 covers local artifacts only.
- I10–I17 are in-process and single-host.
- I18 tests the filesystem/API partition, not a compromised process with the token.
- I20 is a lexical scan and a document, not a hardware test.

No TLA+/Alloy model and no distributed refinement proof exist.
