# E399-R — Cross-Host Replica Proof

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Verdict: `CROSS_HOST_REPLICA_PROOF_SUPPORTED`.**

## What was evolved

Four signed entries were written to the local host and to **45.76.169.191**; the Merkle root was
notarized in the quorum, and the **remote copy alone** was verified — signatures, chain, all four
inclusion proofs and the receipt — with the local replica treated as unavailable.

## Measured

| measure | value |
|---|---|
| remote-only verification | **4/4** signatures, chain intact, **4/4** proofs |
| replication | **4** identical lines on both hosts |
| quorum root | **NOTARIZED**, sequence 1 |
| tampered / truncated remote copy | **rejected / rejected** |
| auditor | clean **8/8**, tampered **6/8** (rejected) |
| tamper suite | **6/6** rejected |
| model calls | **0** |

## Limits

- Two hosts in one administrative domain; four real in-process PBFT engines.
- The log is appended over SSH; there is no distributed transaction across the two files.
- The proof shows membership in the committed root, **not truth**.
- The remote copy is fetched after the writes; a concurrent write needs a fresh root.
- 0 model calls; no third-party audit; external reviewer **NOT OBTAINED**.

## Evidence

- Bundle: <https://clawx.click/evidence/e399r-cross-host-proof-2026-11-26/>
- Seal: **OMEGA-000000464 ALLOWED** · Merkle `ccf0388f…`
- Auditor: `verify_e399r_offline.py` **8/8** · tamper **6/6** rejected
- Pages `/e399r.html` on all four surfaces; `#e399r-front` first below the portal
- Claim `C-E399R` · history chapter · llms.txt · AGI evidence index · replication-kit row
