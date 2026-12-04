# Off-Host Anchoring

Status: **BLOCKED** (G25). Implementation: `cain/aos/anchor.py` (`RemoteAnchor` interface, disabled);
local `FileAnchor` is implemented and tested.

## What exists

- Ed25519 signed receipts over `(mission, journal head, checkpoint, contract digest)`.
- A signer keyring with rotation and revocation, separate from the evidence store.
- An append-only anchor JSONL in a **different directory** from the mission database, with its own hash chain.
- `verify_live` checks the anchor chain, signatures, revocation and the live head.
- The E64 tests prove detection of journal rewrite/append, anchor edit and revoked key.

## Why off-host is blocked

No destination with an independent trust boundary has been authorized for mission evidence. The reachable
replica host is used for source code only; writing tenant evidence there without authorization would violate
the operating constraints. No credentials or destinations were invented.

## Options (for an authorized decision)

| Option | Trust boundary | Notes |
|---|---|---|
| Customer-controlled object storage (WORM) | strongest | needs customer credentials and a retention policy |
| Separate evidence host, append-only file | good if the operator cannot write it | same admin risk if shared |
| Independent append-only log / transparency log | strong, if accepted | requires an external service agreement |
| Second CAIN host with a different admin | moderate | not independent if the same operator controls both |
| Local separate directory (today) | weak | detects accidental/local rewrite only |

## Adapter contract (implemented shape)

```
anchor(mission_id, journal_head, checkpoint, contract_digest) -> receipt row
verify_live(mission_id, journal_head) -> {ok, problems}
```

An off-host adapter must:

1. refuse to overwrite or truncate existing rows;
2. return a receipt the local verifier can check;
3. fail closed on network/auth errors (no "assume anchored");
4. log no evidence content in error messages;
5. be idempotent per head.

## What must not be claimed

Do not say "off-host anchored", "externally witnessed" or "independently timestamped". The local anchor is a
separate-directory file, and an attacker who controls both directories can rewrite both.

## Unblock criteria

- an owner-authorized destination;
- credentials stored outside the repo;
- a recorded write and a read-back verification from a different host;
- a failure test where the destination is unreachable and the mission does not claim an anchor;
- a documented retention/access policy.
