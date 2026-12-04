# MLR — the two-party mission ledger

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

A receipt proves one mission; a ledger proves the history. Completeness is set equality between
the ledger and the **customer's** signed acknowledgements — not the operator's declared count.

- Two tenants × 3 missions; 12/12 attacks rejected by the two-party verifier
- An operator-only verifier still accepts 6 rewrites (drop, drop-tail+redeclare, reorder,
  substitute, replay, invent)
- Both roots NOTARIZED; second host re-verified

Engine `cain/mission_ledger/` · auditor `verify_mlr_offline.py` · page `/mlr.html` · claim `C-MLR`
