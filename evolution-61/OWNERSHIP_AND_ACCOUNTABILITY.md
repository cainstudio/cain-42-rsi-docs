# E61 Ownership and Accountability

## Rule

An agent cannot self-assert ownership. `IdentityRegistry.register()` refuses when:

- the attestation's `signer_pub` equals the agent's `public_key_b64` (`AGENT_CANNOT_SELF_ASSERT_OWNERSHIP`)
- the `owner_id` equals the agent's `identity_id`
- the owner key is not registered to the same organization
- the attestation signature does not verify over `cain61.owner.attestation.v1`
- the attestation is expired or names another agent/organization

The owner attestation binds `agent_id, owner_id, owner_kind (human|org), org, role, issued_at,
expires_at`. It is signed by the owner's key, not the agent's.

## Lifecycle and history

`register`, `suspend`, `activate`, `revoke`, `decommission`, `transfer_ownership` each append a
hash-chained entry to the registry history. Old identity versions are retained; `previous_digest` links
each version. `verify_history()` checks the chain.

## Edge cases

| Case | Behaviour |
|---|---|
| Owner leaves the organization | suspend or transfer ownership; old attestation remains in history |
| Organization transfers ownership | `transfer_ownership` with the new owner's signed attestation; `identity_id` unchanged |
| Agent abandoned | suspend/revoke; identity remains resolvable for evidence |
| Agent compromised | revoke identity and credential; child delegations fail because the parent/actor is not ACTIVE/revoked |
| Organization dissolves | suspend/terminate its trust anchor and federation links; historical evidence remains |
| Credential issuer compromised | revoke credentials by issuer/digest; do not silently re-trust |
| Agent decommissioned | terminal state; no further lifecycle change |
| Ownership dispute | two attestations can exist in history; the registry records which one is current; offline verifiers see `owner.owner_matches` and can reject a mismatch |

## Privacy

Only a namespaced owner id (e.g. `human:bob`) and role are stored. No email, phone or personal profile is
required. A deployment may use an organizational role id instead of a person.

## Limits

The registry is local and administrative. It does not verify a real-world identity document, employment
status or legal authority. That requires an external IAM/HR system, which E61 does not integrate.
