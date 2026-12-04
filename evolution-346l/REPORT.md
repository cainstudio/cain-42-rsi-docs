# E346-L — Signed, Time-Boxed Revocation Lifts

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Verdict: `SIGNED_TIMEBOXED_LIFT`.**

## What was evolved

E345-R made revocation immediate but **permanent**. E346-L adds the governed recovery primitive:
**two distinct external Ed25519 approvers** may lift a live revocation, bound to the exact epoch,
for at most **300 s**. The lift expires automatically, a new revocation invalidates every older
lift, and every malformed approval fails closed. The revocation record is never erased.

Production additions (opt-in; default behaviour unchanged):
`JITCapabilityIssuer.lift_principal(statement, signatures)`, `revocation_epoch(principal)`,
`canonical_lift_statement(...)`, and `is_revoked` now honors a valid, time-boxed lift when
`CAIN_JIT_REVOCATION_ENFORCE=1`.

## Design

8 cells (2 committed salts × 2 grammars × 2 worlds), 5+ OS processes per cell:

| arm | what it tests |
|---|---|
| PARITY | no revocation; must match the in-process run |
| RESUME | pause → revoke → two-approver 60 s lift → continue |
| ONE | one approval refused |
| WRONG | one bad signature refused |
| SELF | the principal as approver refused |
| OVER | a window above 300 s refused |
| EXPIRY | a 5 s lift is valid, then the principal is revoked again |
| NEW_EPOCH | a lift does not survive a new revocation; old statement replay refused |

## Measured

| quantity | result |
|---|---|
| RESUME lifted / accepted / parity | **8/8 · 8/8 · 8/8** (944 reads) |
| PARITY | **8/8** |
| ONE refused / denied | **8/8 · 8/8** |
| WRONG refused / denied | **8/8 · 8/8** |
| SELF refused / denied | **8/8 · 8/8** |
| OVER refused / denied | **8/8 · 8/8** |
| EXPIRY lifted / valid before / re-lapsed | **8/8 · 8/8 · 8/8** |
| NEW EPOCH lifted / replay refused / denied | **8/8 · 8/8 · 8/8** |
| successful lift signatures re-verified | **24/24** |
| model calls / API spend | **0 / $0.00** |

## The recovery contract

`lift_principal` refuses on: no shared store, not revoked, an **epoch mismatch**, a missing,
unknown or **self** approver, fewer than two distinct approvers, a **bad signature**, an expired
window, or a window above `CAIN_JIT_LIFT_MAX_SECONDS` (300 s). A lift is stored with the exact
epoch and `not_after`; the per-call `is_revoked` check consults it, so a fast action loop sees the
lift immediately. After `not_after`, the principal is revoked again with no further action.

The bundle ships all **24** successful lift statements and Ed25519 signatures with the approver
public keys; the standalone verifier re-verifies every signature. Private approver keys stay
private.

## Limits

- Two OS processes on **one host** share SQLite; not multi-host or a network boundary.
- Approver keys are **study-generated** Ed25519 keys; real identity, hardware tokens and KMS are
  not solved.
- A lift is a **time-boxed exception, not an erasure**: the revocation record remains and the
  principal is revoked again after the window.
- The 300 s cap is a configured policy, not a proof that 300 s is the right window.
- Constructed DNF worlds; E306/E334 and the production paths are pinned by SHA-256. One host,
  0 model calls; no third-party audit; external reviewer **NOT OBTAINED**.

## Evidence

- Bundle: <https://clawx.click/evidence/e346l-signed-lift-2026-11-26/>
- Seal: **OMEGA-000000342 ALLOWED**
- Verifier: `verify_e346l_offline.py` **39/39**, including 24/24 lift-signature re-verification
- Tamper: **19/19** re-signed semantic mutations rejected
- Pages: `/e346l.html` on cainstudio.online, mcpgate.online, clawx.click and the HF Space
- Claim `C-E346L` · history chapter · llms.txt · AGI evidence index · replication kit **116/116 PASS** (E346-L 39/39)
- Tests: `tests/test_e346l.py` (9 pass)
