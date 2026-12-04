# E400-R — Chained Epoch Roots

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Verdict: `CHAINED_EPOCH_ROOTS_SUPPORTED`.**

The log rotates its Merkle root in three epochs; each epoch header commits the previous root and is
signed and notarized. An epoch-1 entry stays provable after epoch 3 exists; a wrong-epoch proof, a
tampered header and a truncated epoch are rejected.

## Measured

| measure | value |
|---|---|
| per-epoch proofs | **12/12** |
| root chain | **true** (three headers, each signed + NOTARIZED) |
| old-epoch proof after rotation | **valid** |
| wrong epoch / tampered header / truncation | **rejected / rejected / rejected** |
| auditor | clean **11/11**, tampered **9/11** (rejected) |
| tamper suite | **6/6** rejected |
| model calls | **0** |

## Limits

- One host; four real in-process PBFT engines; the epoch signer is a study key.
- The proof shows membership in the epoch root and chain, **not truth**.
- Each rotation needs its own notarization.
- 0 model calls; no third-party audit; external reviewer **NOT OBTAINED**.

## Evidence

- Bundle: <https://clawx.click/evidence/e400r-chained-epochs-2026-11-26/>
- Seal: **OMEGA-000000466 ALLOWED** · Merkle `b7f61ae1…`
- Auditor: `verify_e400r_offline.py` **11/11** · tamper **6/6** rejected
- Pages `/e400r.html` on all four surfaces; `#e400r-front` first below the portal
- Claim `C-E400R` · history chapter · llms.txt · AGI evidence index · replication-kit row
