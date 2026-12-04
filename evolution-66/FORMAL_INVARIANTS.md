# Formal Invariants — E66

Implementation: `invariants66.py`, `check66.py`. Record: `artifacts/e66/invariants.json`.
Result: **26/26 held**; Z3 `unsat` for I2, I5, I17, I22.

| ID | Property | Check |
|---|---|---|
| I1 | Mission contract immutable | digest unchanged after amendment elsewhere |
| I2 | Graph acyclic | order; Z3 order contradiction |
| I3 | Dependency invalidation propagates | transitive dependents BLOCKED |
| I4 | Completion requires verified nodes | `all_verified` iff all verified |
| I5 | Child grant never expands authority | subset; Z3 |
| I6 | Child operation mission-bound | mission match |
| I7 | Expired grant cannot authorize | EXPIRED |
| I8 | Replay refused | second identical op refused |
| I9 | Revoked child refused | REVOKED |
| I10 | Worker identities distinct | no self-parent, unique ids |
| I11 | Worker cannot exceed grant | ungranted capability denied |
| I12 | Duplicate independent output flagged | duplicate digests |
| I13 | Conflicting results flagged | per-task digests differ |
| I14 | Test provider never labelled real | flag |
| I15 | Provider metadata has no credentials | scan |
| I16 | Mock substitution labelled | substitutions |
| I17 | High-risk needs independent verification | verifier pass; Z3 |
| I18 | Self-verification refused | verifier == actor |
| I19 | Risk tiers monotonic | sorted tiers |
| I20 | Per-child op budget enforced | remaining ≥ 0 |
| I21 | Worker concurrency bounded | active ≤ max |
| I22 | Supervisor disabled by default | no action; Z3 |
| I23 | Supervisor needs external authorizer | NO_AUTHORIZER |
| I24 | Evidence alteration detectable | file digest changes |
| I25 | Tenant isolation | zero overlap |
| I26 | Physical safety authoritative | no override surface |

## Z3 encodings

- I2: `a_before_b ∧ b_before_a ∧ (a_before_b ⇒ ¬b_before_a)` → unsat.
- I5: child capability membership implies parent membership → unsat counterexample.
- I17: `high ∧ complete ∧ (high ⇒ verified) ∧ ¬verified` → unsat.
- I22: `enabled ∧ acted ∧ (acted ⇒ enabled) ∧ ¬enabled` → unsat.

Z3 5.1.0. These prove the rule encoding, not the implementation. The runtime checks bind it to code.

## Assumptions

- Callers use the kernel/authority; direct object construction bypasses checks.
- I5/I7–I9 assume grants are issued by `ChildAuthority`; a copied private key breaks them.
- I12/I13 are structural, not proof of collusion.
- I17 assumes the verifier identity is independent in practice.
- I24 assumes the verifier is given the original manifest.
