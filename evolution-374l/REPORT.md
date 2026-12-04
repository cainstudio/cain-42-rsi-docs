# E374-L — The Leased Queue

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Verdict: `LEASED_QUEUE_CRASH_RECOVERY_SUPPORTED`.**

## What was evolved

E373-D's batch claim had no lease: a leader that died left its batch claimed forever. E374-L adds
**lease_owner / lease_expires_at / attempts**. An expired batch is reclaimed with the **same
batch_id and the same commitments**, so the Merkle root is identical — recovery creates no second
commitment. Study-only fault injection kills a leader after the claim or after the anchor.

## Measured

| arm | accepted | batches | roots | reclaimed rows | max attempts |
|---|---|---|---|---|---|
| leader killed after the claim | **8** | 2 | 2 | **4** | 2 |
| leader killed after the anchor | **8** | 2 | 2 | **4** | 2 |
| healthy leader | **8** | 2 | 2 | **0** | 1 |

Every arm: **8/8** inclusion proofs recompute, **8/8** receipts verify offline, one valid chain,
**8 distinct commitments** and exactly **2 roots** — the re-anchored digest is the same commitment.

## Production change (default off)

- `cain/jit_batch_queue.py`: lease columns + migration; atomic `BEGIN IMMEDIATE` claim with a lease;
  `_reclaim` with the same `batch_id` and commitments; `attempts` bounded by
  `CAIN_JIT_BATCH_MAX_ATTEMPTS`; reclaim-first `lead_once`; `CAIN_JIT_BATCH_NO_LEAD` for submitters;
  `CAIN_JIT_BATCH_FAULT=claim|anchor` (study hook, default off).
- `cain/jit_capability.py`: submitters pass `allow_lead`; queue mode unchanged otherwise.

## Deviation D1 (disclosed, pre-result)

The first live run anchored all eight lifts and wrote both batches (two sequences, eight done rows)
and the lease/reclaim path worked (four rows at attempt 2 in both crash arms). Four submitters in
each crash arm hit their **client-side** 40 s bound while the live quorum was slow and recorded
`ANCHOR_FAILED TIMEOUT` with no ledger row. The waiter bound is now 180 s (anchor timeout 30 s, 3
retries); the failed report is preserved as `E374L_RUN_REPORT.v1.json`. No lease, reclaim, arm,
hypothesis or threshold changed.

## Limits

- Two OS processes plus a leader harness on **one host** sharing one SQLite file (WAL) — not a
  multi-host or network lease.
- Reclaim re-anchors the **same digest**; the quorum may see that digest twice, but no second
  commitment is created. The study verifies "no second commitment", not the absence of a duplicate
  network call.
- Fault injection kills the leader at a chosen point; it is off by default.
- The anchor is a **study** anchor on **cain-mr-03** (quarantined for customer anchoring).
- 0 model calls; no third-party audit; external reviewer **NOT OBTAINED**.

## Evidence

- Bundle: <https://clawx.click/evidence/e374l-leased-queue-2026-11-26/>
- Seal: **OMEGA-000000418 ALLOWED** · Merkle `43f07823…`
- Verifier: `verify_e374l_offline.py` **28/28** · tamper **13/13** rejected
- Pages `/e374l.html` on cainstudio.online, mcpgate.online, clawx.click and the HF Space
- Placement: `#e374l-front` is the **first evidence block immediately below** the pinned
  `#cain-portal` on all three homepages
- Claim `C-E374L` · history chapter · llms.txt · AGI evidence index · replication-kit row
