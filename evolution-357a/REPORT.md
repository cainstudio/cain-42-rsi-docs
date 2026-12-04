# E357-A — Anchor-Before-Accept

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Verdict: `ANCHOR_BEFORE_ACCEPT`.**

## What was evolved

E355-A anchored a ledger head **once**. E357-A makes the anchor a **synchronous gate**: the issuer
computes the pending ledger entry hash, notarizes it in the live 4-replica PBFT Quorum-QaaS, and
accepts the lift only if the quorum returns a receipt for exactly that hash. If the anchor is
unreachable, the lift fails closed and writes nothing.

Opt-in: `CAIN_JIT_ANCHOR_URL` / `CAIN_JIT_ANCHOR_KEY`; without them the issuer behaves as before.

## Measured

| arm | result |
|---|---|
| ANCHORED — three live lifts | **3/3 accepted**, sequences **804521 · 804528 · 804535** |
| receipts re-verified offline | **3/3 NOTARIZED** for their own entry hashes |
| ANCHOR_DOWN — unreachable anchor | **ANCHOR_FAILED URLError**, **0** ledger rows written |
| UNANCHORED — opt-out | **accepted**, no anchor sequence, **1** entry |
| ledger | **4 entries**, chain valid |
| model calls / API spend | **0 / $0.00** |

## What this proves

The recovery action is **gated by the Byzantine quorum**: if the fabric cannot order and commit the
entry hash, the lift does not happen. The anchor receipt is independently verifiable offline. The
production gate trusts the QaaS response (HTTPS + NOTARIZED + digest match); the study re-verifies
each receipt with the published verifier.

## Limits

- Live study: the cluster was reachable at run time; the receipts are reproducible offline.
- The cluster is **cain-mr-03**, operational but **quarantined for customer anchoring** — this is a
  study anchor, not a customer anchor or a safety claim.
- The cluster is vendor-operated in one administrative domain.
- A per-lift anchor adds the live notarization latency to every accepted lift; no latency SLA is
  claimed.
- The API key is read from `.env` and is never written to the report or bundle.
- 0 model calls; no third-party audit; external reviewer **NOT OBTAINED**.

## Evidence

- Bundle: <https://clawx.click/evidence/e357a-anchor-before-accept-2026-11-26/>
- Seal: **OMEGA-000000372 ALLOWED**
- Verifier: `verify_e357a_offline.py` **23/23**, re-verifying the three receipts from the bundle
- Tamper: **15/15** re-signed semantic mutations rejected
- Pages: `/e357a.html` on cainstudio.online, mcpgate.online, clawx.click and the HF Space
- Claim `C-E357A` · history chapter · llms.txt · AGI evidence index · replication kit **130/130 PASS** (E357-A 23/23)
