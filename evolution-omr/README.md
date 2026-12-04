# OMR — operational mission receipts

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

Live gateway decisions (`POST /fabric/try`), each bound to its OMEGA SEAL and verified against
the gateway key the colony does not hold. Two live missions, 6/6 seals bound per mission, 13/13
attacks rejected by the operational verifier, both roots NOTARIZED, second host re-verified.

- Engine: `cain/operational_receipt/` (`run.py`, `verify_omr_offline.py`)
- Scripts: `scripts/evolution_omr/` · Tests: `tests/test_omr.py`
- Bundle: `artifacts/omr/bundle/` · Page `/omr.html` · Claim `C-OMR` · Block `#omr-front`

A signature+chain verifier still accepts a fabricated seal and a seal lifted from another
mission: only a check against the gateway key catches them.
