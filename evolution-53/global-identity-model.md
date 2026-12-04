# Global identity model

`org_id → fleet_id → agent_id` with principal, instance, framework, provider, model, status and
policy version. Agent ids are immutable; a replacement agent gets a new id so historical evidence
is never rewritten.

Four identity states are kept separate: claimed (caller string), registered (row exists),
authenticated (HMAC session), cryptographically verified (Ed25519 capability / hardware
attestation, not implemented here).
