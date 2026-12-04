# E355-A — Live PBFT Anchoring of the Recovery Ledger Heads

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Verdict: `LIVE_LEDGER_ANCHORED`.**

## What was evolved

The recovery ledger is a local SQLite hash chain. E355-A anchors its head in the **live 4-replica
PBFT Quorum-QaaS** (f=1, quorum 3) and verifies the quorum receipt **offline** with the published
standalone verifier.

Two sealed ledger heads were notarized:

- **E354-P** policy-bound lift ledger head A → sequence **803646**
- **E352-Q** lift ledger head B → sequence **803652**

A one-character tampered head and a replay were tested.

## Measured

| item | result |
|---|---|
| live notarization A / B | **NOTARIZED · NOTARIZED** |
| sequences | **803646 · 803652** (distinct) |
| offline verification A / B | **NOTARIZED · NOTARIZED** |
| COMMIT_QC quorum | **3 distinct member signatures, verified offline** |
| tampered head | **NOT_VERIFIED** (receipt A rejects it) |
| replay | **NOTARIZED** for A; **NOT_VERIFIED** for the tampered digest; idempotent flag recorded |
| cluster | **cain-mr-03** (operational; quarantined for customer anchoring) |
| model calls / API spend | **0 / $0.00** |

## What the receipt proves

A receipt proves that a 4-replica Byzantine-fault-tolerant cluster (f=1, quorum 3) **ordered and
committed** the SHA-256 digest at that sequence, and it carries COMMIT/PREPARE quorum certificates
built from the replicas' own signed votes. It does **not** prove what the digest is a hash of, who
submitted it beyond the pseudonymous client id, or the wall-clock time. It is not a safety proof of
every past sequence.

## Limits

- **Live operational anchor**: the cluster was reachable at run time; the study is not reproducible
  offline, but the receipts are.
- The cluster is **cain-mr-03**, operational but **quarantined for customer anchoring**; this is a
  study anchor, not a customer anchor or a safety claim.
- The cluster is vendor-operated in one administrative domain, not an independent witness.
- The API key is read from `.env` and is never written to the report or bundle.
- The ledger host is one machine; 0 model calls; no third-party audit; external reviewer
  **NOT OBTAINED**.

## Evidence

- Bundle: <https://clawx.click/evidence/e355a-pbft-anchored-ledger-2026-11-26/>
- Seal: **OMEGA-000000369 ALLOWED**
- Verifier: `verify_e355a_offline.py` **35/35**, re-verifying both receipts from the bundle with the
  pinned membership; the published QaaS and PBFT certificate verifiers are shipped in the bundle
- Tamper: **17/17** re-signed semantic mutations rejected
- Pages: `/e355a.html` on cainstudio.online, mcpgate.online, clawx.click and the HF Space
- Claim `C-E355A` · history chapter · llms.txt · AGI evidence index · replication kit **126/126 PASS** (E355-A 35/35)
