# E368-B — The Synchronous Batch Anchor

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Verdict: `SYNCHRONOUS_BATCH_ANCHOR_SUPPORTED`.**

## What was evolved

E357-A made the live quorum anchor a **per-action** authorization gate (one consensus round per
lift); E362-B batched a **finished** ledger after the fact. E368-B moves the batch **inside the
issuer** (production code, opt-in): a lift computes a statement commitment, joins a batch, and
blocks until the batch Merkle root is notarized; only then is the row committed, with its inclusion
proof. An unreachable or non-NOTARIZED anchor refuses every lift in the batch and writes nothing.

## Measured

| measure | value |
|---|---|
| 8 lifts, batch 4 | **8 accepted, 2 live anchors** (`4.0×` fewer) |
| sequences | 810365, 810376 (batch) + 810393 (early) + 810396, 810401 (per-entry) |
| inclusion proofs | **11/11** recompute to their anchored root |
| anchor receipts | **13/13** verify offline over **5** distinct commitments |
| synchronous order | every accepted lift has `anchor_finished_at ≤ accepted_at` |
| partial batch (3 of 8) | **1 anchor**, 3 accepted, 3 proofs |
| unreachable anchor | **4/4 `ANCHOR_FAILED`, 0 rows** |
| opt-out control | **2 lifts, 2 per-entry anchors** |
| ledger chains | batch4, early and opt-out all valid |
| model calls / spend | **0 / $0.00** |

## Production change (default off)

- `CAIN_JIT_BATCH_ANCHOR=1` enables the synchronous batch gate; `CAIN_JIT_BATCH_SIZE` and
  `CAIN_JIT_BATCH_TIMEOUT` size it. With the flag unset, the per-entry gate is unchanged.
- New ledger columns: `batch_root`, `batch_proof`, `batch_size`, `anchor_finished_at`.
- `batch_statement_commitment()`, Merkle/inclusion helpers and `batch_anchor_stats()` are exported.
- The read-prev/insert phase is serialized by a process lock **in every mode** (the batch anchor
  happens before the lock; the per-entry anchor inside it), so concurrent lifts cannot fork the
  chain — a defect found by this study's own opt-out control (D2).
- The live anchor now retries 3 times with 1.5 s linear backoff on HTTP 429/5xx and timeouts only;
  definitive refusals and digest mismatches fail closed immediately (D1).

## Deviations (all preserved)

- **D1** — first launch hit transient anchor HTTP errors (one of two batches anchored). Bounded
  retry + 4 s inter-arm spacing added before any successful run. Report v1 preserved.
- **D2** — second launch accepted the batch arm but two concurrent non-batch opt-out lifts forked
  the chain; the commit phase is now serialized in every mode. Report v2 preserved.
- **D3** — reporting only: `live_notarizations` now counts the two per-entry anchors (5, recomputed
  from the raw arms). No row, proof, receipt, arm or hypothesis changed.

## Limits

- The barrier and commit lock are **in-process on one host**; multi-process needs a shared queue and
  a distributed commit lock.
- The commitment is computed **before** the chain insert; the chain and the proof are checked
  separately.
- The anchor is a **study** anchor on **cain-mr-03** (quarantined for customer anchoring), not a
  customer safety claim.
- 0 model calls; no third-party audit; external reviewer **NOT OBTAINED**.

## Evidence

- Bundle: <https://clawx.click/evidence/e368b-synchronous-batch-anchor-2026-11-26/>
- Seal: **OMEGA-000000402 ALLOWED**
- Verifier: `verify_e368b_offline.py` **36/36**
- Tamper: **16/16** mutations rejected
- Pages: `/e368b.html` on cainstudio.online, mcpgate.online, clawx.click and the HF Space
- Placement: the `#e368b-front` block is the **first block immediately below** the pinned
  `#cain-portal` evidence portal on all three homepages
- Claim `C-E368B` · history chapter · llms.txt · AGI evidence index · replication-kit row
