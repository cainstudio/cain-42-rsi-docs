# E397-R — Per-Replica Inclusion Proofs

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Verdict: `PER_REPLICA_INCLUSION_SUPPORTED`.**

## What was evolved

E396-R replicated the apply. E397-R makes each replica **individually verifiable**: the Merkle root of
its entries is notarized in the quorum, and every entry carries an inclusion proof, so a client can
verify **one replica alone** against the committed root.

## Measured

| measure | result |
|---|---|
| proofs | **16/16** recompute to the committed root |
| quorum root | **NOTARIZED**, sequence 2 |
| single replica | **verifies alone** |
| tamper / missing | **rejected / rejected** |
| auditor | clean **10/10**, tampered **8/10** (rejected) |
| tamper suite | **6/6** rejected |
| model calls | **0** |

## Limits

- Four in-process replicas and four real in-process PBFT engines; not multi-host.
- The proof shows membership in the committed root, **not truth**.
- The root must be refreshed when a replica changes.
- 0 model calls; no third-party audit; external reviewer **NOT OBTAINED**.

## Evidence

- Bundle: <https://clawx.click/evidence/e397r-per-replica-proofs-2026-11-26/>
- Seal: **OMEGA-000000458 ALLOWED** · Merkle `4a2c24cf…`
- Auditor: `verify_e397r_offline.py` **10/10** · tamper **6/6** rejected
- Pages `/e397r.html` on all four surfaces; `#e397r-front` first below the portal
- Claim `C-E397R` · history chapter · llms.txt · AGI evidence index · replication-kit row
