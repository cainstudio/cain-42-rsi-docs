# E345-R — Immediate Cross-Process Revocation

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Verdict: `IMMEDIATE_CROSS_PROCESS_REVOCATION`.**

## What was evolved

E344-P found the boundary's weak point: containment through the quarantine manager's cached view
is **eventually consistent** — 135 reads executed after the fence in 3/8 cells. E345-R closes it
with an **opt-in per-call shared revocation epoch** in the production boundary.

- `JITCapabilityIssuer.revoke_principal(principal)` writes a permanent epoch to the shared
  SQLite store; `is_revoked(principal)` is a direct `SELECT`.
- The production interceptor checks it on **every** tool call when
  `CAIN_JIT_REVOCATION_ENFORCE=1` (opt-in; default behaviour unchanged).
- `verify_and_consume` refuses a revoked principal's token **before** claiming its nonce.

8 cells (2 committed salts × 2 grammars × 2 worlds), **5 OS processes per cell**, 0 model calls,
$0 API, 0 weights changed.

## Measured

| arm | result |
|---|---|
| EPOCH — separate supervisor revokes the principal | **8/8 revoked**; **0** post-fence reads; **0** claims; executed == fence **8/8**; typed revocation denial **8/8** |
| PARITY — no revocation | **8/8 exact**; 922 reads; 0 duplicate permits |
| MINT_DENIED — principal revoked before it can mint | **8/8** execute **0** reads; **0** claims; typed denial **8/8** |
| TOKEN_DEAD — permit minted before revocation | **8/8 refused**; 0 accepted; typed `JIT_PRINCIPAL_REVOKED` **8/8** |
| contrast with E344-P's cached path | **135 → 0** post-fence reads |

## Why it works

There is no cached view in this path. A direct per-call `SELECT` decides the call, and the
revocation epoch is permanent and monotonic. A token minted before revocation is dead because
`verify_and_consume` consults the epoch before the nonce claim. The result is a kill switch that a
fast action loop cannot outrun.

## Deviations (pre-result, disclosed)

- **D1** — the first launch recorded the denial **kind** but not the interceptor's reason, so the
  pre-registered "typed revocation" clauses read an empty field even though revoked 8/8, post-fence
  0, executed == fence 8/8, pre-revoked zero reads 8/8 and tokens dead 8/8. The worker now
  captures the reason. Report preserved as `E345R_RUN_REPORT.v1.json`.
- **D2** — the second launch reused the first launch's `ready`/`release` files, so the supervisor
  revoked before the fence (EPOCH executed 4 reads total). The work directory is wiped at start.
  Report preserved as `E345R_RUN_REPORT.v2.json`.
- No design, world, salt, arm, hypothesis or threshold changed; the final run is the third.

## Limits

- Two OS processes on **one host** share SQLite; not a multi-host or network boundary.
- The per-call check is opt-in (`CAIN_JIT_REVOCATION_ENFORCE=1`); default interceptor behaviour is
  unchanged.
- A `SELECT` per tool call costs latency; this study measures correctness and reads, not a latency
  SLA.
- The shared HMAC key is a study secret (only its commitment is published); key management,
  rotation and KMS are not solved.
- The E344-P cached contrast (135) is cited from that sealed bundle, not re-measured here.
- Constructed DNF worlds; E306/E334 and the production paths are pinned by SHA-256. One host,
  0 model calls; no third-party audit; external reviewer **NOT OBTAINED**.

## Evidence

- Bundle: <https://clawx.click/evidence/e345r-immediate-revocation-2026-11-26/>
- Seal: **OMEGA-000000338 ALLOWED**
- Verifier: `verify_e345r_offline.py` **34/34**, including the shipped revocation ledger
- Tamper: **18/18** re-signed semantic mutations rejected
- Pages: `/e345r.html` on cainstudio.online, mcpgate.online, clawx.click and the HF Space
- Claim `C-E345R` · history chapter · llms.txt · AGI evidence index · replication kit **111/111 PASS** (E345-R 34/34)
- Homepage order is newest-first by seal: E345-R (338) sits directly under the newer E347 (339) and above E346 (337) and every older block.
- Tests: `tests/test_e345r.py` (5 pass) plus the JIT/proxy suites (14) and E343-G/E344-P (12/5)
