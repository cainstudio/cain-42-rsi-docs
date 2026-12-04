# E362-B — Batched PBFT Anchoring with Per-Entry Inclusion Proofs

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Verdict: `BATCHED_ANCHOR_PROOFS`.**

## What was evolved

E357-A anchors every lift with one live PBFT call — exact, but one consensus round per action.
E362-B batches a ledger into Merkle roots, anchors each root **once** in the live 4-replica quorum,
and stores a per-entry inclusion proof, so every action remains independently verifiable offline.

## Measured

| measure | value |
|---|---|
| entries | **8** |
| live anchors | **2** (sequences 807335 / 807343) |
| anchor-call reduction | **4.0×** |
| inclusion proofs verified | **8/8** |
| tampered entry rejected | **yes** |
| unreachable anchor | HTTP **0** — nothing recorded |
| ledger chain | **8 entries, valid** |
| model calls / API spend | **0 / $0.00** |

## What this proves

A periodic anchor can cover a batch while each action stays provable: the inclusion proof binds an
entry to the anchored Merkle root, and the quorum commits the root. Batching amortises the
consensus round without giving up per-entry verifiability.

## Limits

- The batching coordinator is study-side; the issuer still anchors per entry when its gate is enabled.
- A batch is anchored after its entries are written; E357-A's synchronous accept gate is not combined with batching here.
- The anchor is a **study** anchor on cain-mr-03 (quarantined for customer anchoring), not a customer safety claim.
- One host; 0 model calls; no third-party audit; external reviewer **NOT OBTAINED**.

## Evidence

- Bundle: <https://clawx.click/evidence/e362b-batched-anchor-2026-11-26/>
- Seal: **OMEGA-000000384 ALLOWED**
- Verifier: `verify_e362b_offline.py` **28/28**
- Tamper: **15/15** mutations rejected
- Pages: `/e362b.html` on cainstudio.online, mcpgate.online, clawx.click and the HF Space
- Claim `C-E362B` · history chapter · llms.txt · AGI evidence index · replication-kit row
