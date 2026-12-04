# E352-Q — Lift Quotas and the Revocation-Event Ledger

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Verdict: `LIFT_QUOTA_ENFORCED`.**

## What was evolved

E350-G bounded **one epoch** (one lift per revocation). A principal with revocation authority can
still loop revoke → lift forever. E352-Q bounds the **principal**:

- **Lifetime lift quota** (`CAIN_JIT_LIFTS_PER_PRINCIPAL`).
- **Rolling-window quota** (`CAIN_JIT_LIFTS_PER_WINDOW` per `CAIN_JIT_LIFT_WINDOW_SECONDS`).
- **`repeated_cycle` flag** on a lift after two prior lifts.
- **Append-only, hash-chained revocation-event ledger** (`jit_revocation_events`), one event per
  revocation.

Recovery abuse is the mirror image of a kill bypass; this closes it.

## Design

8 cells (2 committed salts × 2 grammars × 2 worlds), 3 worker processes per cell:
PARITY, QUOTA (four revoke/lift cycles with a lifetime cap of 3), WINDOW (four cycles with a cap
of 2 per 2 s and a 2.2 s wait), plus a global ledger collection.

## Measured

| quantity | result |
|---|---|
| PARITY | **8/8** |
| lifetime quota: first three / fourth | **8/8 accepted · 8/8 refused** `LIFT_QUOTA_EXHAUSTED` |
| repeated-cycle flag on the third lift | **8/8** |
| rolling window: third / after 2.2 s | **8/8 refused** `LIFT_WINDOW_EXHAUSTED` · **8/8 allowed** |
| revocation events / chain | **64 / true** |
| lift ledger / chain | **48 / true** |
| lift signatures re-verified | **48/48** |
| model calls / API spend | **0 / $0.00** |

## The recovery contract

`revoke_principal` appends an event to `jit_revocation_events` (hash-chained). `lift_principal`
checks, in order: the v2 reason/ticket, the epoch, one lift per epoch, the lifetime quota, the
rolling window, the 300 s window and the two-approver signature. A lift after two prior lifts
carries `repeated_cycle: true`.

## Deviation (pre-result, disclosed)

**D1** — `revoke_principal` did not append to the revocation-event ledger; it did after the fix.
No result existed before the fix; no world, salt, arm, hypothesis or threshold changed.

## Limits

- Two OS processes on **one host** share SQLite; not multi-host or a network boundary.
- The quotas (3 lifetime, 2 per 2 s in the test) are **policy**, not proofs of the right policy.
- The reason and ticket are recorded and signed, not validated against an external ticketing system.
- The ledgers are hash-chained for detection in the verifier; SQLite itself is not tamper-proof.
- Constructed DNF worlds; E306/E334 and production paths pinned by SHA-256. One host, 0 model calls;
  no third-party audit; external reviewer **NOT OBTAINED**.

## Evidence

- Bundle: <https://clawx.click/evidence/e352q-lift-quota-2026-11-26/>
- Seal: **OMEGA-000000362 ALLOWED**
- Verifier: `verify_e352q_offline.py` **36/36**, rebuilding both chains and re-verifying 48 signatures
- Tamper: **20/20** re-signed semantic mutations rejected
- Pages: `/e352q.html` on cainstudio.online, mcpgate.online, clawx.click and the HF Space
- Claim `C-E352Q` · history chapter · llms.txt · AGI evidence index · replication kit **121/121 PASS** (E352-Q 36/36)
- Tests: `tests/test_e346l.py` (9) and `tests/test_e350g.py` (4) unchanged and passing
