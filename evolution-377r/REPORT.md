# E377-R — The Receipt Store

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Verdict: `RECEIPT_STORE_DUPLICATE_AUDIT_SUPPORTED`.**

## What was evolved

E374-L proved a reclaim creates no second *commitment*, but could not show what the quorum received.
E377-R records every anchor attempt (digest, batch, attempt, receipt). A leader is killed **after**
storing the receipt and before writing the batch results; a survivor reclaims and re-anchors the same
digest. The store makes the replay auditable.

## Measured

| measure | value |
|---|---|
| crash arm | **8 lifts, 2 roots, 3 receipts** |
| duplicate submission | **one digest, two done attempts** |
| sequences | **813684 / 813691** — the quorum committed the digest twice |
| receipts | both **NOTARIZED**, same digest |
| proofs / chain | **8/8**, valid |
| healthy arm | 2 roots, **one attempt per digest** |
| store retrieval | every receipt fetchable by sequence |
| live notarizations | 5 |
| model calls / spend | **0 / $0.00** |

## The honest finding

The quorum **does not deduplicate by digest across these submissions**: the replayed digest received a
second sequence. The safety property is not "the quorum anchors once"; it is "a second submission is
the **same commitment**" (same Merkle root). E377-R makes the duplicate network call visible and
proves it creates no second authorization object.

## Production change (default off)

- `cain/jit_receipt_store.py`: `jit_anchor_receipts(digest, batch_id, attempt, state, sequence,
  receipt)`; begin before the anchor, finish after; retrieval by digest, sequence or all.
- `cain/jit_batch_queue.py`: `_lead` records the attempt and receipt; `CAIN_JIT_BATCH_FAULT=receipt`
  kills the leader after the receipt is stored (study hook, default off).

## Limits

- Two OS processes plus leader harnesses on **one host** sharing one SQLite file — not a multi-host
  or network lease.
- The store records what **this host** sent and received; a receipt is evidence of the quorum's answer
  for that digest, not of the submitter's identity.
- A duplicate submission may return the same or a new sequence; the study reports which and proves no
  second commitment.
- The anchor is a **study** anchor on **cain-mr-03** (quarantined for customer anchoring).
- 0 model calls; no third-party audit; external reviewer **NOT OBTAINED**.

## Evidence

- Bundle: <https://clawx.click/evidence/e377r-receipt-store-2026-11-26/>
- Seal: **OMEGA-000000422 ALLOWED** · Merkle `e18caff0…`
- Verifier: `verify_e377r_offline.py` **34/34** · tamper **12/12** rejected
- Pages `/e377r.html` on cainstudio.online, mcpgate.online, clawx.click and the HF Space
- Placement: `#e377r-front` is the **first evidence block immediately below** the pinned
  `#cain-portal` on all three homepages
- Claim `C-E377R` · history chapter · llms.txt · AGI evidence index · replication-kit row
