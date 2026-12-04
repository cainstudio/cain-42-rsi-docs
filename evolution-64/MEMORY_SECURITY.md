# Memory Security — encryption, integrity, provenance

Implementation: `cain/aos/memory.py`, `cain/aos/crypto.py`.
Tests: `test_encryption_hides_journal_checkpoint_and_memory_plaintext`,
`test_encryption_rotation_revocation_and_field_binding`, E63 memory tests, lab A11–A16.

## At-rest encryption

When a `FieldCipher` is supplied, `content` and `provenance` are stored as
`enc1:<key_id>:<nonce>:<ciphertext+tag>`, AES-256-GCM. Associated data:

- content: `memory:content:<tenant>:<memory_id>`
- provenance: `memory:prov:<tenant>:<memory_id>`

Copying a ciphertext into another row fails because the AAD differs. Copying it to another tenant fails for the
same reason. The keyring is a separate 0600 JSON file; keys are 32 random bytes.

## Verified behaviour

| Property | Test |
|---|---|
| Plaintext absent from `m.db` and WAL | greps the raw bytes for a known secret |
| Ciphertext readable with the key | `query`/`get` return the original |
| Old ciphertext readable after rotation | retained keys decrypt |
| Revoked key refuses decryption | `CryptoError` |
| Wrong keyring fails | `CryptoError` |
| AAD field binding | swapped ciphertext fails |
| Chain still verifies | `verify_chain` recomputes over decrypted plaintext |
| Wrong keyring fails backup restore | `restore_backup` raises |

## Integrity

Per-mission SHA-256 chain over `(id, tenant, mission, class, key, content, truth, confidence, provenance,
created_at, prev_hash)`. DELETE is blocked by a trigger. UPDATE remains possible at SQL level (E63 weakness 2);
the chain detects it, and with encryption the attacker must also have the key to produce a readable value.

E64 did **not** add an UPDATE trigger. Why: correction is a legitimate operation (write a new version), while
silent row replacement is not; the chain is the detector. Adding a blanket UPDATE trigger would break
tombstoning (which is an UPDATE by design). This is recorded as a remaining weakness rather than claimed fixed.

## Provenance and truth

Every record stores `provenance.actor`, `mission_id`, `written_at`. `truth` is OBSERVED, VERIFIED, DERIVED,
ASSERTED or CONTRADICTED. Agent-asserted content is not upgraded.

The five-way distinction the specification asks for maps as:

1. observed → `OBSERVED`
2. inferred → `DERIVED`
3. told (prompt/instruction) → `ASSERTED`
4. external system confirmed → `VERIFIED`
5. uncertain → low `confidence` with `ASSERTED`/`DERIVED` (no separate UNKNOWN label; that is a gap)

## Retrieval explanation

`query` returns the full record, including `truth`, `confidence`, `provenance`, `created_at` and `valid_until`.
That is the explanation of **why it was eligible**. There is no scoring model: retrieval is a filter plus a
newest-first order, so there is no ranked "relevance" to explain. Do not describe it as semantic retrieval.

## Authorization separation

`grants_authority` is written `false` by the store, `authority_effect` is `"none"`, `executable` is `false`.
Invariant I3 checks every row in the scenario. No code path reads a memory record to authorize an operation.

## Poisoning

Write-time regex quarantine for a small pattern set; quarantined rows are invisible to `query`; release
requires a named human. This is heuristic. The stronger control remains that memory cannot authorize.

## Remaining limits

- No encryption of the access log, keys, or indexes.
- No per-row key; one tenant keyring.
- No retention scheduler.
- No encryption-at-rest claim for a host where the attacker can read process memory while the runtime holds the key.
