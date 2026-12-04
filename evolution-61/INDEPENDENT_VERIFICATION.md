# E61 Independent Verification

## Offline verifier

`cain/identity_federation/verifier.py::OFFLINE_VERIFIER` is a standalone script. It imports only the
standard library and `cryptography`; it does **not** import CAIN.

```bash
python3 verify_identity.py bundle.json --anchors anchors.json --owners owners.json \
  --audience cain-mcp --resource-org org:acme
```

## Statuses

`VALID`, `INVALID`, `EXPIRED`, `REVOKED`, `UNKNOWN_ISSUER`, `UNKNOWN_REVOCATION_STATE`,
`INCOMPLETE_CHAIN`, `INVALID_DELEGATION`, `UNSUPPORTED_FORMAT`.

## Checks

Identity schema/lifecycle, owner attestation signature and owner/agent match, credential signature and
claims, trust anchor pinning, federation link signatures and status, revocation evidence hash chain and
target state, delegation signatures/ancestry/attenuation/expiry, witness identity binding, and effective
scope/resources.

## Trust limitation

A valid signature proves that a key signed data. It does not prove the asserted identity is truthful, the
owner is legitimate, the workload is uncompromised, or the operation was authorized. The verifier proves
integrity and binding, not truth. The pinned anchors and owner keys must be obtained out of band.

## Tested

`tests/test_e61_lab_verifier.py` verifies a valid bundle, tampered identity, missing anchors (UNKNOWN_ISSUER),
incomplete revocation evidence (UNKNOWN_REVOCATION_STATE), expired credential (EXPIRED), unsupported kind
(UNSUPPORTED_FORMAT), and runs the standalone script to `VALID` and to a non-zero exit on tampering.
