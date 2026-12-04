# Evidence Trust — receipts, anchoring, offline verification

Implementation: `cain/aos/anchor.py`, `cain/aos/verify.py`,
`scripts/evolution63/verify_e63_offline.py`.
Tests: `test_anchor_*`, `test_encrypted_mission_exports_a_plaintext_verifiable_bundle`.

## Trust model

A signature proves that a holder of a particular key signed a particular canonical record. It does **not**
prove that the record is true, that the signer was honest, or that a third party audited it. Trust in the
configuration is explicit:

1. The verifier trusts the public key it is given (pinned) or the keyring it was handed.
2. The anchor is trusted only if it is outside the writer's reach.
3. The artifact digest links an execution claim to bytes on disk at export time.
4. Nothing proves the host was not compromised *before* the anchor write.

## Receipts

`SignerKeyring` stores Ed25519 private keys as PKCS8 in a 0600 file, separately from the evidence database.
`sign(body)` returns `{receipt: {schema, key_id, body, signed_at}, sig, public_key}`.
`verify` checks the key id is known, not revoked, and the signature over canonical JSON.

Rotation keeps old keys for verification. Revoking the active key is refused until another is active; a revoked
key fails verification.

## Anchor

`FileAnchor` appends rows of `{seq, prev, mission_id, journal_head, receipt, anchored_at, digest}` to a JSONL
file in a **different directory** from the mission store. Each row is digest-chained and signed.
`verify_live(mission_id, journal_head)` checks:

- the anchor row chain;
- every receipt signature and revocation state;
- the live journal head equals the latest anchored head for that mission.

## What is detected

| Attack | Detection |
|---|---|
| Edit a journal event | journal `prev_hash`/digest fails |
| Delete a journal event | `seq` gap / head mismatch |
| Append after the anchor | head differs from anchor |
| Edit an anchor row | anchor chain digest fails |
| Replace an anchor receipt | signature fails |
| Use a revoked signer key | `signing key revoked` |

## What is **not** detected

A writer who controls **both** the mission store and the anchor can rewrite both consistently. Local anchoring
raises the bar; it does not remove the need for an off-host anchor.

The bundle's `manifest.json` is itself an input to verification. An attacker who rewrites the bundle and its
manifest passes a local check. That is why the anchor directory must be separate and why off-host anchoring is
the correct next step.

## Off-host anchoring status

`RemoteAnchor` exists as an interface and is **BLOCKED**: no authorized remote write path was selected in E64.
The two reachable replica hosts are used for source replication only, not for evidence writes, and nothing was
written to their filesystems beyond the repository backup path. Do not claim off-host evidence anchoring.

## Offline verifier

`verify_e63_offline.py` (stdlib only) checks:

- file digests against the manifest;
- journal `seq`/`prev_hash`/digest and head;
- checkpoint digest;
- memory chain;
- plan digest;
- every plan step has a result;
- every `EXECUTED` (or reconciled) step has an event;
- artifact digests match the effect record;
- denied/skipped steps produced no artifact;
- required lifecycle events exist.

It prints `RESULT: VERIFIED` only when all checks pass, otherwise a typed problem list. It still cannot prove
truth, only integrity and coverage.
