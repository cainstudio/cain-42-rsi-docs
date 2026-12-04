# Causal physical-effect ledger

INTENT (agent) → DECISION, PERMIT (CAIN) → DISPATCH (gateway) → DEVICE_ACK (plant: "accepted", never "completed") →
OBSERVATION (observer, embeds the plant-signed state) → EFFECT (reached / not reached, recomputed by the verifier).
Standalone verifier: `cain/physical_fabric/verify_ledger.py` (no CAIN imports). This run: {"digest": "5a4992e68f4257d2d16786b3ed8c31ff8613370149ea2a31880092871f632bff", "path": "/root/cain-studio-platform/artifacts/evolution-59/ledger.json", "records": 28};
verify **VERIFIED**; tampered effect claim **NOT_VERIFIED**
(EFFECT_CLAIM_CONTRADICTS_OBSERVATION:pmt-a2331f08ba48e1a0, RECORD_ID_MISMATCH@6); observation removed **NOT_VERIFIED**.
The observer is CAIN-operated: OBSERVED, not independently verified.
