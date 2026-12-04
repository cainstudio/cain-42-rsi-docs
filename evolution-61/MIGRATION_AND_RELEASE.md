# E61 Migration and Release

## Compatibility

- E60 witnesses without `identity_binding` remain valid under the old rules; they are **legacy/unbound**,
  not retroactively identity-verified.
- New E61 witnesses carry `identity_binding` and are rejected by E60 if the binding is not current at
  commit.
- Existing SKUs, URLs, evidence bundles and signed records are unchanged.

## Schema versioning

All E61 objects carry `schema` (`cain61.*.v1`). Future changes must add a new version; do not reinterpret
v1. The JSON schemas are in `docs/evolution-61/schemas/`.

## Legacy identity migration

Existing `cain/substrate/identity_engine.py` records and `platform-gateway/cain_agent_identity.py` SVIDs
are **not silently trusted** by E61. A migration must:

1. create an E61 `AgentIdentity` with an explicit owner attestation;
2. map the legacy key to `public_key_b64` and the legacy id to `identity_id`;
3. record `registration_evidence_digest` of the legacy record;
4. mark the legacy credential as `LEGACY_UNVERIFIED` until re-issued;
5. keep the old evidence; do not fabricate historical identity fields.

## Rollback

E61 is additive. To roll back:
- stop issuing identity-bound witnesses;
- keep the `identity_binding` field in historical records (it is signed; removing it breaks evidence);
- route the boundary to the legacy E60 path;
- do not delete the registry history or revocation entries.

## Release checklist

- [x] E61 tests pass (33)
- [x] E60 tests pass (11 passed, 3 skipped)
- [x] Offline verifier agrees
- [x] No private keys in new files
- [ ] Full repository test suite (not run in this pass)
- [ ] Independent audit (not obtained)
