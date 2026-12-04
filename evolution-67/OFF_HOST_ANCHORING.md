# Off-Host Anchoring

Status: **BLOCKED** (G067).

## Implemented

- Ed25519 signed receipts over journal head/checkpoint/contract digest.
- Signer keyring rotation/revocation.
- Append-only local anchor JSONL in a separate directory, chained and signed.
- Verifier checks signature, revocation, chain and live head.

## Why blocked

No authorized independent destination or credentials exist. Writing customer evidence to the source replica
host would share the same operator/failure domain and would not be independent. No destination was invented.

## Requirements to close

1. An owner-authorized destination (customer-controlled object storage with retention, or an independent log).
2. Credentials outside the repo, used only by the anchor process.
3. Append-only write with an idempotency key per head.
4. Read-back verification from a different host.
5. Failure test: unreachable destination → no anchor claim.
6. Retention/access policy and a named data owner.

## Honest statement

> Evidence is chained and signed, and anchored to a separate local directory. It is not off-host anchored and
> not externally witnessed.
