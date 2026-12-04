# Independent Verification

Implementation: `highrisk.py`, `reference_missions67.py`, `evidence66/67.py`, verifiers.

## Criteria defined before execution

Each reference mission declares a success criterion and a verification method:

- repo analysis: parent recomputes findings from source;
- data analysis: parent recomputes statistics;
- code fix: parent runs a reference test the worker did not write.

A verification record binds task, actor, verifier, expected/actual digest, scope, tier and pass/fail. The verifier
cannot equal the actor.

## Completion

`MissionControlKernel` refuses COMPLETED without passing evidence for every criterion. High-risk work additionally
requires independent verification records; the v4 bundle verifier checks no self-verification and no failed
tier ≥ 2 record.

## Offline

`verify_e67_offline.py` + shipped v3/v2 verifiers use the standard library and do not import CAIN. The evidence
store can index a verified bundle; it does not replace verification.

## Limits

- Verifier identity is a string in one process.
- Deterministic recomputation works for tool outputs, not subjective reports.
- No external reproducibility service.
- Manifest trust remains until off-host independence exists.


## Fabric v5 verification (2026-11-13)

`scripts/evolution68/verify_e68_offline.py` re-checks the manifest signature, every file and artifact digest, grant
and ticket signatures, result signatures and ticket bindings, an ALLOW decision per executed task, verification
independence and recompute equality, no self-verification, the event slice, provider classes and secret leakage,
endurance labels, anchoring honesty and field accounting. It imports only the standard library and `cryptography`.

Bundles for 100/250/500/1,000 workers verify. The 100-worker bundle also verifies in the browser with WebCrypto
(Ed25519 + SHA-256); Node WebCrypto validation: signature true, 32/32 files, chain true, 100 verifications,
0 self-verified. Trust still requires pinning the authority key out of band; a local bundle is not externally
anchored.
