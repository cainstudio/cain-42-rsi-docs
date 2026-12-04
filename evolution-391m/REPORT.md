# E391-M — Quorum-Sealed Shared Memory

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Verdict: `QUORUM_SEALED_MEMORY_PROOFS_SUPPORTED`.**

## What was evolved

E381-M gave agents one shared memory. E391-M makes it a **service with a proof**: the tenant chain
head is notarized in the PBFT quorum, a **standalone auditor** replays the export from a clean copy,
reads require a **signed grant**, retention hides expired records, and a deletion leaves an
**append-only tombstone** proving which prior entry it supersedes.

## Measured

| measure | value |
|---|---|
| records | **20** (4 agents × 5) + 1 tombstone (chain 21) |
| quorum seals | pre-deletion **1**, final **2**, both **NOTARIZED**; export head == receipt digest |
| auditor (clean copy) | **22/22**; a tampered export is **rejected** |
| read grants | no grant **GRANT_REQUIRED**; wrong tenant **GRANT_MISMATCH**; valid grant reads |
| retention | **18** visible, **2** hidden; chain keeps 20 |
| deletion | tombstone targets the prior hash; chain **21**, visible **18** |
| model calls / spend | **0 / $0.00** |

## Honest finding

Deletion is **logical redaction**: the original entry remains in the append-only log, hidden by the
tombstone. **True erasure needs encryption keys and is not claimed.**

## Honest limits

- In-process PBFT quorum (four real engines); one host; one SQLite file.
- The auditor proves integrity and quorum binding, not the truth of a record.
- Grants are signed by a study grantor key; real identity/KMS is not solved.
- Retention is a service view, not a storage guarantee.
- 0 model calls; no third-party audit; external reviewer **NOT OBTAINED**.

## Evidence

- Bundle: <https://clawx.click/evidence/e391m-quorum-sealed-memory-2026-11-26/>
- Seal: **OMEGA-000000437 ALLOWED** · Merkle `7dd4f5f3…`
- Verifier/auditor: `verify_e391m_offline.py` **22/22** · tamper **8/8** rejected
- Pages `/e391m.html` on cainstudio.online, mcpgate.online, clawx.click and the HF Space
- Placement: `#e391m-front` is the **first evidence block immediately below** the pinned
  `#cain-portal` on all three homepages
- Claim `C-E391M` · history chapter · llms.txt · AGI evidence index · replication-kit row
