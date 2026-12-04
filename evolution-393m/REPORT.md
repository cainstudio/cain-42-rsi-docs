# E393-M — Quorum-Ordered Memory

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Verdict: `QUORUM_ORDERED_COMPACTED_MEMORY_SUPPORTED`.**

## What was evolved

Each append's payload digest is **notarized before the append**; a deletion destroys the per-record
key and emits a signed **attested destruction receipt**; **compaction** rewrites the log with a signed
checkpoint and drops the erased entry, so the ciphertext is gone from both hosts.

## Measured

| measure | value |
|---|---|
| quorum-ordered appends | **6/6** NOTARIZED, payload digests match, sequence recorded |
| quorum refusal | status **503**, **0** appended |
| destruction | receipt verifies; key gone; **KEY_DESTROYED** |
| compaction | **7** lines on both hosts, identical; marker absent both |
| audit (compacted, from replica) | **12/12** |
| timestamped artifact tamper | **10/12** (rejected: checkpoint signature + retained set) |
| tamper suite | **7/7** rejected |
| model calls / spend | **0 / $0.00** |

## Honest finding

Compaction removes the erased ciphertext from the log, but this is **not a secure wipe** of the
underlying disk. The quorum orders the payload digest; the append itself is a file write on two hosts,
not a replicated state-machine apply. The custodian is a software key, not an HSM.

## Limits

- Four real in-process PBFT engines; two hosts in one administrative domain.
- The append is not a replicated state-machine apply.
- Compaction overwrites the log; no secure-wipe guarantee.
- The auditor verifies integrity, quorum receipts and declared omissions, not truth.
- 0 model calls; no third-party audit; external reviewer **NOT OBTAINED**.

## Evidence

- Bundle: <https://clawx.click/evidence/e393m-quorum-ordered-memory-2026-11-26/>
- Seal: **OMEGA-000000450 ALLOWED** · Merkle `50dcf710…`
- Auditor: `verify_e393m_offline.py` **12/12** · tamper **7/7** rejected
- Pages `/e393m.html` on cainstudio.online, mcpgate.online, clawx.click and the HF Space
- Placement: `#e393m-front` is the **first evidence block immediately below** the pinned `#cain-portal`
- Claim `C-E393M` · history chapter · llms.txt · AGI evidence index · replication-kit row
