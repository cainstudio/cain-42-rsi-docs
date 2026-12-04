# E358-C — The Full Governed-Recovery Contract in One Sequence

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Verdict: `GOVERNED_RECOVERY_END_TO_END`.**

## What was evolved

Each gate of the recovery line was proven separately. E358-C exercises them in **one live
sequence**:

- a policy signed by two approvers **and a separate policy admin**;
- a **per-epoch** budget and a **lifetime** quota;
- a **v2 policy-bound ledger**;
- a **live PBFT anchor-before-accept** gate.

Remove any gate and the run fails closed.

## Measured

| item | result |
|---|---|
| L1 / L2 / B1 | accepted, sequences **805286 · 805297 · 805306** |
| Receipts re-verified offline | **3/3 NOTARIZED** |
| Second lift in the same epoch | **LIFT_BUDGET_EXHAUSTED** |
| Third lifetime lift | **LIFT_QUOTA_EXHAUSTED** |
| Policy without the admin | **POLICY_INVALID carol** |
| Unreachable anchor | **ANCHOR_FAILED URLError**, **0** ledger rows |
| Tampered receipt | **NOT_VERIFIED** |
| Ledger | **3 policy-bound anchored entries**, chain valid |
| Model calls / API spend | **0 / $0.00** |

## What this proves

The recovery contract holds as a single sequence: the policy and the admin gate the budget, the
quotas gate per-epoch and lifetime use, the ledger binds the policy, and the live Byzantine quorum
gates acceptance. A lift exists only when **every** gate holds.

## Limits

- Live study: the cluster was reachable at run time; the receipts are reproducible offline.
- `cain-mr-03` is operational but **quarantined for customer anchoring** — a study anchor, not a
  customer anchor or a safety claim.
- Study-generated keys; real identity/KMS is not solved.
- A per-lift anchor adds live notarization latency; no SLA is claimed.
- The production gate trusts the QaaS response; the study re-verifies every receipt offline.
- 0 model calls; no third-party audit; external reviewer **NOT OBTAINED**.

## Evidence

- Bundle: <https://clawx.click/evidence/e358c-governed-recovery-2026-11-26/>
- Seal: **OMEGA-000000375 ALLOWED**
- Verifier: `verify_e358c_offline.py` **25/25**
- Tamper: **14/14** re-signed semantic mutations rejected
- Pages: `/e358c.html` on cainstudio.online, mcpgate.online, clawx.click and the HF Space
- Claim `C-E358C` · history chapter · llms.txt · AGI evidence index · replication kit **133/133 PASS** (E358-C 25/25)
- Homepage order is newest-first by seal: E358-C (375) is in the top five, under the newer E359/E358-S/E358 and above E357/E357-A.
