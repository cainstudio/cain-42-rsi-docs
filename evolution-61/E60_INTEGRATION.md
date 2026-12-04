# E61 Integration with Evolution 60

## What changed in E60

`cain/causal_authority/witness.py` now accepts an optional `identity_binding` in `issue_witness`. It is
included in the signed body. `evaluate` checks `state["identity_binding"] == body["identity_binding"]`
when the witness carries one; a mismatch makes the witness ineligible, so the typed decision cannot be
`ALLOW_COMMIT`. This is additive and backward compatible: witnesses without `identity_binding` behave as
before (E60 tests: 11 passed, 3 skipped).

## Binding contents

`cain61.identity.binding.v1`: `identity_id, identity_digest, owner, org, trust_domain, credential_digest,
delegation_root, acting_agent, delegation_leaf, registry_head, status`.

## Sequence

`IdentityBoundCommit.issue_bound_witness`:
1. verify identity/owner/credential/trust/delegation/revocation
2. build the binding
3. call `W.issue_witness(..., principal=owner, agent=acting_agent, organization=org,
   identity_binding=binding)`

`IdentityBoundCommit.authorize`:
1. recompute the identity check
2. require the witness body's binding and agent/org/principal to match
3. call `W.evaluate` with the binding in state
4. execute only on `ALLOW_COMMIT`

## Historical migration

Old E60 records have `identity_binding = None`. They are **not** reinterpreted as identity-verified. A
verifier must report `IDENTITY_NOT_BOUND` for them (or treat them as legacy), not upgrade them. New records
with identity binding are distinguishable by the field and by the binding schema version.

## Limit

The binding proves the witness was issued while a particular identity bundle was valid and that the same
binding was supplied at commit time. It does not prove the external workload is uncompromised or that the
owner is a real person.
