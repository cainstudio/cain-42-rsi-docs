# Offline Verification

Command:

```bash
python3 scripts/evolution66/verify_e66_offline.py <bundle-dir>
```

The script imports only the Python standard library and the E65 verifier shipped in the same bundle. It does
not import `cain` or any application runtime.

## Checks

1. v2 base: files, journal chain, memory chain, ClawX chain, plans, decision coverage, effects, determination.
2. v3 file digests for every new file and artifact.
3. Graph digest, duplicate node ids, unknown dependency ids.
4. Child grants: self-parent, operation overrun, parent presence, capability/side-effect/expiry expansion.
5. High-risk: self-verification, failed tier ≥ 2 verification, digest mismatch.
6. Providers: execution class in the allowed set; no `api_key`, `authorization:`, `bearer `, `sk-` material.
7. Daemon: if enabled, audit must exist.
8. Completion: a COMPLETED determination cannot pass if base checks failed.

Exit 0 only on success; otherwise a typed problem list.

## Measured

The demo mission (real `CAIN-A75-024` engine + child worker + independent verifier + ClawX plan) verifies with
`RESULT: VERIFIED`, determination `COMPLETED`, 3 grants, 1 worker. Tampering `graph.json` fails.

## Limits

The verifier trusts `manifest.json` for pins; a consistent rewrite of the bundle passes locally. Off-host
anchoring is required to close that, and is BLOCKED. The verifier also cannot prove artifact truth.
