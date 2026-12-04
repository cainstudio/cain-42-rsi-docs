# E353-P — Signed Recovery Policy

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Verdict: `SIGNED_RECOVERY_POLICY`.**

## What was evolved

E352-Q's quotas were **environment variables**: anyone with process control could raise them
silently. E353-P makes the recovery budget a **signed artifact**:

- A canonical policy statement (`lifts_per_epoch`, `lifetime_cap`, `window_cap`, `window_s`,
  `max_window_s`, `min_approvers`, `approvers`, `issued_at`, `not_after`).
- Signed by **two distinct external Ed25519 approvers**.
- Verified by the issuer on **every lift**; a tampered, one-approver, expired or missing policy
  **fails closed**.
- Each lift records the **policy hash**, so the decision is attributable to a policy version.
- Opt-in: without `CAIN_JIT_LIFT_POLICY`, the environment defaults still work.

## Design

8 cells (2 committed salts × 2 grammars × 2 worlds), 7 worker processes per cell: PARITY, OK
(four revoke/lift cycles under the signed policy), TAMPERED, ONE, EXPIRED, MISSING, NO_POLICY.

## Measured

| arm | result |
|---|---|
| PARITY | **8/8** |
| signed policy: first three / fourth | **8/8 accepted · 8/8 refused** `LIFT_QUOTA_EXHAUSTED` |
| policy hash on the first three | **8/8** |
| tampered after signing | **8/8 refused** `POLICY_INVALID` |
| one approver | **8/8 refused** `POLICY_INVALID` |
| expired | **8/8 refused** `POLICY_EXPIRED` |
| missing file | **8/8 refused** `POLICY_INVALID` |
| no policy (env defaults) | **8/8 accepted** |
| model calls / API spend | **0 / $0.00** |

## The policy contract

`CAIN_JIT_LIFT_POLICY` points to `{statement, signatures}`. The issuer verifies the two Ed25519
signatures over the canonical statement, checks `not_after`, and uses the statement's values for
the per-epoch budget, lifetime quota, rolling window and max window. A configured but invalid or
expired policy refuses every lift.

## Limits

- Two OS processes on **one host** share SQLite; not multi-host or a network boundary.
- The policy values are policy, not proofs of the right policy.
- A signed policy does **not** stop an operator from replacing it with another validly signed
  policy by the same approvers.
- The lift records the policy hash, but the ledger chain does not yet include it.
- Approver keys are study-generated Ed25519 keys; real identity/KMS is not solved.
- Constructed DNF worlds; E306/E334 and production paths pinned by SHA-256. One host, 0 model calls;
  no third-party audit; external reviewer **NOT OBTAINED**.

## Evidence

- Bundle: <https://clawx.click/evidence/e353p-signed-policy-2026-11-26/>
- Seal: **OMEGA-000000365 ALLOWED**
- Verifier: `verify_e353p_offline.py` **40/40**, re-verifying the policy signatures
- Tamper: **20/20** re-signed semantic mutations rejected
- Pages: `/e353p.html` on cainstudio.online, mcpgate.online, clawx.click and the HF Space
- Claim `C-E353P` · history chapter · llms.txt · AGI evidence index · replication kit **123/123 PASS** (E353-P 40/40)
