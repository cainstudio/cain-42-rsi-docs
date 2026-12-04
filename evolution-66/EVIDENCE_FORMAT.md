# Evidence Format v3

Implementation: `cain/aos/evidence66.py`. Verifier: `scripts/evolution66/verify_e66_offline.py`.

## Contents

v3 includes the v2 bundle (events, plans, decisions, checkpoints, memory, resources, ClawX, determination) plus:

| File | Contents |
|---|---|
| `graph.json` | nodes, dependencies, critical path, completion, invalidation, digest |
| `workers.json` | worker identities, grants, results, collusion/conflict analysis |
| `child_grants.json` | grants, attenuation fields, revocation, audit |
| `providers.json` | configured specs (credential env names only), health, usage, substitutions, cost |
| `high_risk.json` | independent verification records |
| `daemon.json` | supervisor enabled flag and audit/actions |
| `recovery.json` | recovery summary |
| `manifest.json` | v3 schema, file digests, heads, graph digest, counts, determination |

## Version compatibility

The v3 verifier loads the shipped v2 verifier for base checks; the v2 verifier accepts both v2 and v3 manifest
schemas. A v2 bundle still verifies with the v2 script.

## Guarantees

- File digests and journal/memory/ClawX chains.
- Graph digest and dependency ids.
- Child grants: no self-parent, no op overrun, parent present, no capability/side-effect/expiry expansion.
- High-risk: no self-verification, no digest mismatch, tier ≥ 2 records passed.
- Provider usage classes are from the allowed set; no credential material in `providers.json`.
- Completion determination and base checks agree.

## Not guaranteed

Truth of engine verdicts, non-compromise of the host, independence of the local anchor, or that a manifest
rewrite is impossible. See `LIMITATIONS_AND_UNVERIFIED_CLAIMS.md`.
