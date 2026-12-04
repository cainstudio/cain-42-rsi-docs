# E360-R — Two-Person Policy-Admin Rotation

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Verdict: `POLICY_ADMIN_ROTATED`.**

## What was evolved

A policy admin key cannot be forever. E360-R pins a root admin and rotates it with a statement
signed by **both** the outgoing and the incoming key. After rotation, policies signed by the retired
admin are refused; a retired key loses budget authority.

## Measured

| scenario | result |
|---|---|
| baseline (root carol, no chain) | **accepted** |
| old-admin policy after carol→dave | **POLICY_ADMIN_ROTATED** |
| new-admin policy after the rotation | **accepted** |
| one-signature rotation | **POLICY_ROTATION_INVALID** |
| wrong-signer rotation | **POLICY_ROTATION_INVALID** |
| broken chain | **POLICY_ROTATION_INVALID** |
| replay of the same link | **POLICY_ROTATION_INVALID BROKEN_CHAIN** |
| ledger | **2 policy-bound v2 entries**, chain valid |
| model calls | **0** |

## What this proves

The budget setter is replaceable by a two-person signed rotation, and a retired key cannot set the
budget. This is the key-lifecycle half of the separation of duties.

## Limits

- The rotation chain is a local JSON file; a real deployment needs a protected/anchored store.
- Keys are study-generated Ed25519 keys; real identity/KMS is not solved.
- The root admin is pinned by an environment variable; protecting that pin is operator work.
- No live PBFT anchor in this study (E357-A/E358-C cover anchoring).
- 0 model calls; no third-party audit; external reviewer **NOT OBTAINED**.

## Evidence

- Bundle: <https://clawx.click/evidence/e360r-policy-admin-rotation-2026-11-26/>
- Seal: **OMEGA-000000379 ALLOWED**
- Verifier: `verify_e360r_offline.py` **23/23**
- Tamper: **13/13** re-signed semantic mutations rejected
- Pages: `/e360r.html` on cainstudio.online, mcpgate.online, clawx.click and the HF Space
- Claim `C-E360R` · history chapter · llms.txt · AGI evidence index · replication kit **137/137 PASS** (E360-R 23/23)
