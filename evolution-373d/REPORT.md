# E373-D — The Cross-Process Batch Anchor

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Verdict: `CROSS_PROCESS_BATCH_ANCHOR_SUPPORTED`.**

## What was evolved

E368-B batched lifts inside one process. E373-D moves the batch into a **shared SQLite queue**:
two OS processes submit statement commitments; exactly one claims each batch under `BEGIN
IMMEDIATE`, anchors the batch Merkle root once in the live quorum, and writes inclusion proofs back;
each process commits its ledger row under `BEGIN IMMEDIATE`, so one hash chain is ordered across the
processes. Opt-in (`CAIN_JIT_BATCH_QUEUE_DB` + `CAIN_JIT_BATCH_ANCHOR=1`).

## Measured

| measure | value |
|---|---|
| 2 processes × 4 lifts, batch 4 | **8 accepted, 2 batches, 2 live anchors** (812033 / 812036) |
| leaders | **two different processes**, one batch each |
| inclusion proofs | **8/8** recompute to their anchored root |
| receipts | **8/8** verify offline over **2** roots |
| cross-process chain | **valid**; every lift accepted after its anchor |
| unreachable anchor | **0 rows**, **4** queue errors, every submission refused |
| opt-out control | **2** lifts, **2** per-entry anchors |
| model calls / spend | **0 / $0.00** |

## Production change (default off)

- `cain/jit_batch_queue.py`: shared queue with atomic batch claim (`BEGIN IMMEDIATE`), leader anchor,
  per-entry inclusion proofs, typed failure state, and a hard deadline so a dead leader cannot cause
  a silent accept.
- `cain/jit_capability.py`: queue mode commits the ledger row under `BEGIN IMMEDIATE`; the batch
  anchor always happens before the row exists; per-entry opt-out is unchanged.
- Dropped connections (`RemoteDisconnected` / `ConnectionResetError`) are retried with the bounded
  anchor retry budget; an `ECONNREFUSED` still fails immediately.

## Deviation D1 (disclosed, pre-result)

The first live run completed the cross-process arm (8 lifts, 2 batches, 2 anchors, 8/8 proofs and
receipts, one chain), the down arm and every cross-process hypothesis. The opt-out control was refused
by a transient QaaS connection drop. The dropped-connection retry and a 6 s pause before the control
were added; no world, arm, hypothesis or threshold changed. The failed report is preserved as
`E373D_RUN_REPORT.v1.json`.

## Limits

- **Two OS processes on one host sharing one SQLite file** (WAL) — not a multi-host or network boundary.
- A claimed batch whose leader dies **fails closed** at the hard deadline; crash recovery of a claimed
  batch is not implemented.
- The commitment is computed before the chain insert; chain and proof are checked separately.
- The anchor is a **study** anchor on **cain-mr-03** (quarantined for customer anchoring).
- 0 model calls; no third-party audit; external reviewer **NOT OBTAINED**.

## Evidence

- Bundle: <https://clawx.click/evidence/e373d-cross-process-batch-2026-11-26/>
- Seal: **OMEGA-000000410 ALLOWED**
- Verifier: `verify_e373d_offline.py` **36/36**
- Tamper: **14/14** mutations rejected
- Pages: `/e373d.html` on cainstudio.online, mcpgate.online, clawx.click and the HF Space
- Placement: `#e373d-front` is the **first evidence block immediately below** the pinned `#cain-portal`
  on all three homepages (seal 410 was the newest at publication)
- Claim `C-E373D` · history chapter · llms.txt · AGI evidence index · replication-kit row
