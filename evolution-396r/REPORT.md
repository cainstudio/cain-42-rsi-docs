# E396-R — Replicated Apply + Custodian-Attested Erasure

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Verdict: `REPLICATED_APPLY_CUSTODIAN_SUPPORTED`.**

## What was evolved

E393-M ordered the append digest. E396-R applies each entry to **four replica logs only after the
quorum commits its digest**; a failed apply on any replica aborts the whole write. Each per-record key
is held by a **custodian** software service: destruction requires a **signed owner request** and returns
a verifiable, hash-chained attestation; unwrap is refused afterwards.

## Measured

| measure | value |
|---|---|
| replicas | **4/4 identical heads**, **4** entries each, every entry quorum-ordered |
| failed apply | write refused, **0** appended, all heads unchanged |
| destruction | **CUSTODIAN_KEY_DESTROYED**; attestation verifies; retained key unwraps |
| bad request | **CUSTODIAN_REFUSED_BAD_REQUEST** |
| auditor | clean **11/11**, tampered replica **8/11** (rejected) |
| tamper suite | **6/6** rejected |
| model calls / spend | **0 / $0.00** |

## Honest limits

- Four real in-process PBFT engines; four apply logs in **one process**, not a distributed state machine across hosts.
- The custodian is a **software** Ed25519/AES key service, **not an HSM**; its key is in process memory.
- Destruction is **key-level**: the ciphertext remains in the replica logs.
- The auditor verifies integrity, quorum receipts and the custodian log, **not truth**.
- 0 model calls; no third-party audit; external reviewer **NOT OBTAINED**.

## Evidence

- Bundle: <https://clawx.click/evidence/e396r-replicated-apply-2026-11-26/>
- Seal: **OMEGA-000000454 ALLOWED** · Merkle `8a9e81cf…`
- Auditor: `verify_e396r_offline.py` **11/11** · tamper **6/6** rejected
- Pages `/e396r.html` on cainstudio.online, mcpgate.online, clawx.click and the HF Space
- Placement: `#e396r-front` is the **first evidence block immediately below** the pinned `#cain-portal`
- Claim `C-E396R` · history chapter · llms.txt · AGI evidence index · replication-kit row
