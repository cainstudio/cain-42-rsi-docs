# Execution permit (`cain59.permit`)

Required bindings (a permit missing any is refused, `MISSING_BINDING`): permit_id, agent, organization, device, asset,
action, command_digest, trajectory_digest, world_digest, envelope (+ envelope_digest), capability_digest,
authority_digest (delegation chain), policy_digest, safety_clearance_required, approval_ref, issued_at, expires_at,
nonce, sequence, revocation_epoch. Gateway enforcement order: CAIN signature (pinned) → bindings → asset/device →
action → command and trajectory digests → envelope digest → expiry and future-dated → revoked permit/agent and
revocation epoch → independent envelope re-check → fresh signed plant state (age, world digest, payload, start pose)
→ fresh signed safety clearance for the same world digest → nonce + sequence consumed atomically → signed dispatch.
Revocation is conservative: a newer epoch invalidates every permit issued under an older one.
