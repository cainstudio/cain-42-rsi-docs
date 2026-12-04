# E354-P — Policy-Bound Lift Ledger and Policy-Admin Separation

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Verdict: `POLICY_BOUND_LEDGER`.**

## What was evolved

E353-P left two limits: the lift recorded the policy hash but the **ledger chain did not bind it**, and
the same two approvers who lift could also set the budget. E354-P closes both:

- **Separate policy-admin role.** The policy statement names a `policy_admin` distinct from the two
  lift approvers, and the issuer requires the admin's Ed25519 signature as well. A policy without the
  admin, or signed only by the admin, fails closed.
- **Policy-bound ledger (v2).** Every new lift entry uses
  `sha256('v2|' + base + '|' + policy_hash)`, so the entry is cryptographically tied to the policy
  version that authorized it. Legacy v1 entries (no policy hash) keep the original formula and remain
  verifiable.

## Measured (8 cells, all 8/8)

| arm | result |
|---|---|
| PARITY | **8/8** |
| Three-signature policy: first three / fourth / hash | **8/8 · 8/8 refused `LIFT_QUOTA_EXHAUSTED` · 8/8** |
| Policy without the admin | **8/8 refused** `POLICY_INVALID` |
| Policy signed only by the admin | **8/8 refused** `POLICY_INVALID` |
| Policy edited after signing | **8/8 refused** `POLICY_INVALID` |
| Two policies: both lifts / distinct hashes | **8/8 · 8/8** |
| Ledger entries | **40 v2 (policy-bound) + 8 v1 (legacy)**, chain valid |
| No policy (env defaults) | **8/8 accepted** (v1 entry) |
| model calls / API spend | **0 / $0.00** |

## The contract

The policy statement is `{schema, lifts_per_epoch, lifetime_cap, window_cap, window_s,
max_window_s, min_approvers, approvers, policy_admin, issued_at, not_after}`. It requires two
distinct lift approvers **and** a distinct policy admin. A lift entry with a policy hash uses the v2
formula; an entry without one keeps the v1 formula. `lift_ledger()` exposes the policy hash on every
row.

## Limits

- Two OS processes on **one host** share SQLite; not multi-host or a network boundary.
- The three keys (two approvers + admin) are study-generated Ed25519 keys; real identity/KMS is not
  solved.
- Role separation is in code; it does not stop a human who controls all three keys.
- The v2 formula binds new entries; old v1 entries keep their original formula.
- Constructed DNF worlds; E306/E334 and production paths pinned by SHA-256. One host, 0 model calls;
  no third-party audit; external reviewer **NOT OBTAINED**.

## Evidence

- Bundle: <https://clawx.click/evidence/e354p-policy-bound-ledger-2026-11-26/>
- Seal: **OMEGA-000000368 ALLOWED**
- Verifier: `verify_e354p_offline.py` **44/44**, re-verifying every policy signature and rebuilding
  the v1/v2 ledger chain
- Tamper: **21/21** re-signed semantic mutations rejected
- Pages: `/e354p.html` on cainstudio.online, mcpgate.online, clawx.click and the HF Space
- Claim `C-E354P` · history chapter · llms.txt · AGI evidence index · replication kit **125/125 PASS** (E354-P 44/44)
- Tests: E346-L 9, E350-G 4, and the JIT/proxy suites pass
