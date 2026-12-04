# Effect assurance

Stages recorded for a governed PostgreSQL effect: ACTION → DECISION(ALLOW) → DECISION(PREPARED) → COMMIT → EFFECT →
OBSERVATION. The observer runs in a separate interpreter with a read-only database role and its own key; it reads the
committed row and `cain.effects`.

Bundle: {"digest": "6e496714af646985204073dce92e216e2107305ebecaf9dffcc6cc18d8e03bee", "nodes": 13}. Standalone verifier (`scripts/evolution57/verify_causal_bundle.py`, no CAIN
imports): **VERIFIED**, confidence `OBSERVED_BY_CAIN_OPERATED_OBSERVER`.
Tampered copy (effect value digest changed): **NOT_VERIFIED** —
NODE_ID_MISMATCH:d1f682d27584, NODE_SIGNATURE_INVALID:d1f682d27584, OBSERVATION_CONTRADICTS_EFFECT.

The observer is CAIN-operated, so the result is OBSERVED, not INDEPENDENTLY_VERIFIED. Git and Terraform effects are
recorded as COMMIT/EFFECT nodes but have no signed observer yet.
