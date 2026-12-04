# E392-M — Two-Host Governed Memory

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Verdict: `TWO_HOST_ENCRYPTED_MEMORY_SUPPORTED`.**

## What was evolved

E391-M sealed only the head on one host and deleted by redaction. E392-M replicates the **log itself**
to two hosts (local + `45.76.169.191`) on every write; the head is notarized in the PBFT quorum; the
export is fetched from the **independent replica** and audited there; values are AES-256-GCM encrypted,
and deleting a record **destroys its per-record key** (true key-erasure).

## Measured

| measure | value |
|---|---|
| replicated writes | **10** entries + 1 tombstone = **11** lines on both hosts, byte-identical |
| quorum seal | sequence **1**, **NOTARIZED**, head == receipt digest |
| independent-replica audit | **10/10** |
| divergence | **detected**; replica **restored** |
| at rest | ciphertext only; export has **no plaintext and no key** |
| erasure | deleted record **KEY_DESTROYED**; marker absent on both hosts and the key store; tombstone targets the prior hash; a retained record still decrypts |
| model calls / spend | **0 / $0.00** |

## Honest finding

Erasure is **key-level**: the ciphertext remains in the append-only log, unrecoverable without the
destroyed key. **True byte-level erasure needs compaction and is not claimed.** A host that kept a copy
of the key could still decrypt; key custody is not solved.

## Honest limits

- Two hosts in the same administrative domain; the quorum is four real in-process PBFT engines.
- The log is a JSONL file appended over SSH; there is **no distributed transaction** across the two files.
- Erasure is key-level; the ciphertext is not scrubbed.
- The key store is a JSON file on both hosts; key custody is not solved.
- The auditor proves integrity and quorum binding, not the truth of a record.
- 0 model calls; no third-party audit; external reviewer **NOT OBTAINED**.

## Evidence

- Bundle: <https://clawx.click/evidence/e392m-two-host-memory-2026-11-26/>
- Seal: **OMEGA-000000443 ALLOWED** · Merkle `8b59b481…`
- Auditor: `verify_e392m_offline.py` **10/10** · tamper **8/8** rejected
- Pages `/e392m.html` on cainstudio.online, mcpgate.online, clawx.click and the HF Space
- Placement: `#e392m-front` is the **first evidence block immediately below** the pinned
  `#cain-portal` on all three homepages
- Claim `C-E392M` · history chapter · llms.txt · AGI evidence index · replication-kit row
