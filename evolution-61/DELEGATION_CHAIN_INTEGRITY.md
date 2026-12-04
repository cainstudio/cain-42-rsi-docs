# E61 Delegation Chain Integrity

## Grant

A `DelegationGrant` is signed by the **parent agent's** key and binds:

`grant_id, parent_agent, child_agent, parent_credential_digest, parent_grant_id, scope, resources,
audience, issued_at, expires_at, nonce, depth, signer_pub`.

`cain/identity_federation/delegation.py::issue_grant` and `verify_delegation_chain`.

## Enforced properties

- parent/child link is contiguous; `parent_grant_id` must match the previous grant
- depth is 1..max (default 5)
- no duplicate grant ids / cycles
- signature verifies with the parent's registered key
- scope is a subset of the parent scope
- resources are within the parent resource patterns (`*`, prefix, exact)
- audience must equal the expected audience
- expiry cannot outlive the parent credential/grant
- parent and child must be ACTIVE and not revoked
- the leaf must be the acting identity
- the first grant must cite the exact parent credential digest
- root actor is preserved (`root_actor`), intermediate actors are retained in the chain

## Attacks covered

`tests/test_e61_federation_delegation.py` and `artifacts/e61/lab.json` cover delegation laundering,
scope/resource expansion (re-signed with the parent key), expired chain, wrong audience, missing ancestry,
revoked parent, two-hop chain, cross-org leaf substitution, duplicate/cycle and forged ancestry.

## Limit

A grant proves the parent key signed a bounded authority. It does not prove the parent was authorized to
grant that authority in the first place; the parent credential and E60 policy must also pass.
