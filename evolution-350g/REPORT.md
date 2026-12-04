# E350-G — Bounded, Auditable Revocation Lifts

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Verdict: `LIFT_GOVERNANCE_BOUNDED`.**

## What was evolved

E346-L gave a permanent kill a two-person, 300-second, epoch-bound undo. E350-G bounds and audits
the recovery itself:

- **v2 lift statement** carries a signed **reason** and **ticket**.
- **One lift per revocation epoch** (`CAIN_JIT_LIFTS_PER_EPOCH=1`): a second lift, or a replay of
  the first, is refused `LIFT_BUDGET_EXHAUSTED`.
- A new revocation creates a new epoch with a fresh, separately audited budget.
- Every accepted lift is an **append-only, hash-chained ledger** entry.

A recovery primitive without a budget is a bypass; this closes that.

## Design

8 cells (2 committed salts × 2 grammars × 2 worlds), 6 OS processes per cell: PARITY, RESUME
(pause → revoke → v2 lift → continue), and one governance process testing the second lift, replay,
a new epoch, no reason, no ticket, and probes.

## Measured

| quantity | result |
|---|---|
| RESUME lifted / accepted / parity | **8/8 · 8/8 · 8/8** (923 reads) |
| second lift in the same epoch | **8/8 refused** `LIFT_BUDGET_EXHAUSTED` |
| replay of the first statement | **8/8 refused** |
| new epoch: lift / probe allowed | **8/8 · 8/8** |
| no reason refused / denied | **8/8 · 8/8** |
| no ticket refused / denied | **8/8 · 8/8** |
| PARITY | **8/8** |
| ledger entries / chain valid | **16 / true** |
| every successful lift appears once | **true** (16 lifts) |
| lift signatures re-verified | **16/16** |
| model calls / API spend | **0 / $0.00** |

## The recovery contract

The v2 statement is `{schema, principal, revocation_epoch, not_after, approvers, nonce, reason,
ticket}`, signed by two distinct external Ed25519 approvers. `lift_principal` refuses: no shared
store, not revoked, epoch mismatch, a second lift in the epoch, missing reason/ticket, self/unknown
approver, fewer than two approvers, a bad signature, an expired window, or a window above 300 s.
Every accepted lift is appended to the hash-chained ledger with its reason, ticket and approvers.

## Deviations (pre-result, disclosed)

- **D1** — the governance worker did not store the new-epoch statement/signatures, so they could
  not be independently re-verified. Stored now; no result existed before the fix.
- **D2** — the first full run completed all 8 cells but the ledger checker called `.hexdigest()` on
  an already-hex `sha()` result, so no report was written and no row was retained. Fixed in the
  checker only.
- No world, salt, arm, hypothesis, threshold or production code changed.

## Limits

- Two OS processes on **one host** share SQLite; not multi-host or a network boundary.
- The lift budget (1 per epoch) and the 300 s window are **policy**, not proofs of the right policy.
- The reason and ticket are **recorded, not validated** against an external ticketing system.
- The ledger chain detects edits in the verifier; SQLite itself is not tamper-proof.
- Approver keys are study-generated Ed25519 keys; real identity/KMS is not solved.
- Constructed DNF worlds; E306/E334 and production paths pinned by SHA-256. One host, 0 model calls;
  no third-party audit; external reviewer **NOT OBTAINED**.

## Evidence

- Bundle: <https://clawx.click/evidence/e350g-lift-governance-2026-11-26/>
- Seal: **OMEGA-000000351 ALLOWED**
- Verifier: `verify_e350g_offline.py` **36/36**, rebuilding the ledger chain and re-verifying 16 signatures
- Tamper: **21/21** re-signed semantic mutations rejected
- Pages: `/e350g.html` on cainstudio.online, mcpgate.online, clawx.click and the HF Space
- Claim `C-E350G` · history chapter · llms.txt · AGI evidence index · replication kit **118/118 PASS** (E350-G 36/36)
- Tests: `tests/test_e346l.py` (9) unchanged and passing
