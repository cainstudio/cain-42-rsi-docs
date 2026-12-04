# Independent Verification

Implementation: `highrisk.py`, `reference_missions67.py`.

## Requirement

A producing worker cannot certify its own output. `IndependentVerifier` refuses verifier == actor, missing
verifier, digest mismatch and scope mismatch.

## Reference missions

| Mission | Independent check |
|---|---|
| repo analysis | parent recomputes findings from the source and compares canonical digests |
| data analysis | parent recomputes mean/min/max from the CSV and compares digests |
| code fix | parent runs a reference test file the worker did not write |

Verification records are included in the v4 bundle and checked (no self-verification, no failed tier ≥ 2).

## Risk tiers

Tier ≥ 2 requires independent verification; tier ≥ 4 additionally requires a named human approval. Tier 5
(physical) requires both and never bypasses safety controllers.

## Limits

- Verifier identity is a string in one process, not a separate organization.
- Deterministic recomputation is strong for tool outputs, not for subjective reports.
- No external reproducibility service.
- No cryptographic signature on each verification record beyond bundle hashing.
