# Effect-level evidence

Stages and what produces them (`cain/causal_authority/evidence.py`):

| Stage | Produced by | Note |
|---|---|---|
| PROPOSED | ACTION node signed by the agent | the agent's claim |
| AUTHORIZED | DECISION (ALLOW) signed by the decision service | |
| DISPATCHED / ACCEPTED / EXECUTED / COMMITTED | COMMIT + EFFECT nodes signed by the boundary inside the write transaction | for the transactional store these coincide; for external services they are distinct stages in `external.run_external` |
| OBSERVED | OBSERVATION signed by a separate observer **process** with its own key, re-reading the store read-only | measures the governed store only |
| INDEPENDENTLY_VERIFIED | only when the observer's operator is listed by the verifier as independent | never reached in this repository: every observer is CAIN-operated |

Bundle (`cain57.causal-evidence-bundle.v1`): every node reachable backwards from the tips, revocations touching them, trust roots, operators, and stated limits.

Verifiers: `scripts/evolution57/verify_causal_bundle.py` (Python, no CAIN imports) and `sdk/typescript/causal_verify.mjs` (Node, independent second implementation of the core checks). The verifier takes trust roots from its own file, never from the bundle. Confidence output: `OBSERVED_BY_CAIN_OPERATED_OBSERVER`, `COMMITTED_NOT_OBSERVED`, or `INDEPENDENTLY_VERIFIED`.

Known limit: a bundle producer can omit a revocation node. Without a signed revocation-log checkpoint (E52 transparency log) a verifier cannot detect that omission. Anchoring revocations in the E52 log is on the roadmap.
