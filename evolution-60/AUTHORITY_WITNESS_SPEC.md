# Authority Witness (`cain60.authority.witness.v1`)

_Generated 2026-11-13T02:59:55Z from the implementation in this repository. Tests: `python3 -m pytest -q tests/test_evolution60_commit.py tests/test_evolution60_live.py tests/test_causal_authority_product.py tests/test_evolution57_causal.py` (run in `/root/e60-venv`, which has `psycopg`)._

Fields: principal, agent, organization, task, operation, resource, parameters + parameters_digest, policy_digest,
policy_epoch, capability_digest, authority_scope, resource_scope, dependencies, approval_ref, authority_epoch,
resource_version, issued_at, expires_at, nonce, sequence, revocation_epoch, graph_root, parent_authorization,
witness_id.

`witness_id = "wit-" + sha256(body without witness_id)[:24]`; signature is Ed25519 over the canonical body.

Evaluation is deliberately five-valued:
- AUTHENTIC: signature verifies under the pinned key.
- AUTHORIZED: operation, resource and parameters are inside the bound scope and match exactly.
- FRESH: witness not expired; every dependency version+digest matches and is within max_age.
- ELIGIBLE: policy digest/epoch current, revocation epoch not advanced, resource version current, approval valid,
  nonce unused.
- COMMITTABLE: all four.

A valid signature alone never returns `ALLOW_COMMIT`.
