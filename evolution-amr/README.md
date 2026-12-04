# AMR — the anchored, key-scoped mission receipt

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

GMR proved a receipt needs a plan declared before the mission. AMR adds the other half:
**authority is a lease, not a permission** — a valid signature never proves the signer was
allowed to sign *that* step.

- Engine: `cain/anchored_receipt/` (`receipt.py`, `run.py`)
- Auditor: `cain/anchored_receipt/verify_amr_offline.py` (imports no CAIN code); ships
  `verify_qaas_receipt.py` + `verify_pbft_qc_bundle.py` for the anchor
- Scripts: `scripts/evolution_amr/` · Tests: `tests/test_amr.py`
- Bundle: `artifacts/amr/bundle/` · public https://clawx.click/evidence/amr-anchored-mission-receipt-2026-11-28/
- Page `/amr.html` · snapshot `/amr-snapshot.json` · claim `C-AMR` · block `#amr-front`

## Result

Two receipts, two live anchors (`NOTARIZED`, sequences in the snapshot), one second host
(different machine-id) re-verifying both. The scoped verifier rejects **11/11** tampering
classes on both salts; a signature+chain verifier still accepts exactly four:
truncated tail, altered declared plan, **delegate out of scope**, **delegate after its epoch**.

## Limits

Constructed algebra; a designed attacker holding one delegated key and no root key; the
quorum is the vendor-operated cain-mr-03 in one administrative domain; the second host is in
the same domain, not an independent witness; 0 model calls; external reviewer **NOT OBTAINED**;
not general RSI.
