# GMR — the governed mission receipt

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

One signed artifact for a whole bounded-RSI campaign: three generations of verified reuse over one
governed shared memory, three signed colony votes, nine capability measurements, two seals.

- Engine: `cain/mission_receipt/` (`domain.py`, `memory.py`, `receipt.py`, `run.py`)
- Auditor: `cain/mission_receipt/verify_gmr_offline.py` (imports no CAIN code)
- Scripts: `scripts/evolution_gmr/` (freeze, finalize, tamper, seal, publish, verify_public)
- Tests: `tests/test_gmr.py`
- Bundle: `artifacts/gmr/bundle/` · public https://clawx.click/evidence/gmr-governed-mission-receipt-2026-11-28/
- Page: `/gmr.html` · snapshot `/gmr-snapshot.json` · claim `C-GMR` · block `#gmr-front`

## Result

Capability ladder (sealed, 24 tasks per cell, both salts): 4 primitives 24/24/24,
8 primitives 0/24/24, 12 primitives **0/0/24**.

The full receipt verifier rejects **9/9** tampering classes on both salts. A chain-only verifier
accepts exactly two: **a truncated tail** and **an altered declared plan length**. The receipt
declares its plan before the mission and pins its head, so omission and truncation are detectable.

Governance is load-bearing: the unverified arm admitted **42** false records and lost **4** sealed
tasks at 12 primitives; the verified arm admitted none; the frozen arm stayed at 0/24; the isolated
arm reached **2/3** of 24.

## Limits

Constructed permutation algebra; complete closures per generation; a designed nine-class attacker
who holds no signing key; two salts on one host; 0 model calls; external reviewer **NOT OBTAINED**;
not general RSI. **AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL.**
