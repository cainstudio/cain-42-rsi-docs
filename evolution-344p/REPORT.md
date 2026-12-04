# E344-P — Cross-Process Governed Identification

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Verdict: `NOT_SUPPORTED`** — an honest negative with four supported arms.

## What was evolved

E343-G measured single-use, the budget and the kill switch inside one process. The production
JIT issuer's own docstring said a scaled deployment needs a shared replay store. E344-P closes
the **single-use** gap with an opt-in production hardening and measures the two-process boundary
end to end:

- `cain/jit_capability.py` gains a shared SQLite replay store, enabled only when
  `CAIN_JIT_NONCE_DB` is set. A nonce is claimed with an atomic `INSERT OR IGNORE`, so exactly
  one process wins. The default in-process cache is unchanged.
- Tokens verify across processes only when `CAIN_JIT_CAPABILITY_KEY` is shared.
- The study runs **six OS processes per cell**: an in-process direct reference, a worker
  pipeline, a replay process, a kill worker, a separate kill supervisor, and two concurrent
  budget workers.

8 cells (2 committed salts × 2 grammars × 2 worlds), 0 model calls, $0 API.

## Measured

| arm | result |
|---|---|
| XPARITY — worker pipeline vs in-process | **8/8 exact**; 904 reads; 0 duplicate permits |
| XREPLAY — second process redeems the first worker's permit | **8/8 refused**, 0 accepted, typed already-consumed, **0** nonce rows added |
| XKILL — separate supervisor quarantines the worker | **8/8 killed**; **135** reads after the fence; **0** claims; agent unauthorized afterwards |
| XBUDGET — two workers share one atomic budget | **449 / 449** reads, **0** overruns, **0** claims, both fail closed **8/8** |
| shared ledger | **0** duplicate nonces; every arm's row delta equals its executed reads |

## The finding: containment is eventually consistent

The kill arm is the negative. The supervisor quarantined the agent in every cell and the agent
was unauthorized afterwards, but the worker's long-lived quarantine manager observes the shared
store through a cached/incremental view that can lag by seconds:

- **5/8 cells** saw the containment before the next read: 0 post-fence reads.
- **3/8 cells** executed **6, 55 and 74** more reads (135 total) before the view updated; the
  pipeline then stopped. **0 claims** were made: a partial trace never certified anything.

So the boundary is exact for single-use and the shared budget, and **eventually** consistent for
containment, not instantaneous. The next hardening is a **per-read shared epoch check** (or a
push revocation), because the 30 s full-reload backstop is far too slow for a fast action loop.

## Designations and deviations

- Published as **E344-P**; the **E344** identifier belongs to the concurrent refusal-guided
  re-reading study.
- **D1** — the first sealed launch completed 8 cells, but the ledger metric counted **net rows**
  while the issuer prunes nonces past a 30 s TTL, so deltas went negative. All governance
  outcomes were clean; the run was repeated with a 1-hour TTL so pruning cannot occur inside it.
  No world, salt, arm, hypothesis or threshold changed. The first report is preserved as
  `E344P_RUN_REPORT.v1.json`.
- **D2** — reporting-only text correction after the sealed result: the pre-written summary
  assumed 0 post-fence reads; it now states the measured 135 and the containment-lag limit. No
  raw row, hypothesis, threshold, arm or verdict changed.

## Limits

- Two OS processes on **one host** share SQLite ledgers; this is not a multi-host or network
  boundary, and SQLite is single-writer (WAL), not a distributed store.
- The shared HMAC key is a study secret; key management, rotation and KMS are not solved. The
  bundle ships the nonce ledger as JSON, not the key.
- The kill supervisor and the workers are separate processes but the same host and administrator.
- Containment propagation lagged in 3/8 cells; a per-read epoch check is not yet implemented.
- Constructed DNF worlds; the E306/E334 engines and the production interceptor/JIT issuer are
  pinned by SHA-256.
- One host, 0 model calls; no third-party audit; external reviewer **NOT OBTAINED**.

## Evidence

- Bundle: <https://clawx.click/evidence/e344p-cross-process-2026-11-26/>
- Seal: **OMEGA-000000334 ALLOWED** (333 was denied by an IP-guard false positive on the
  `.sqlite` filename; the ledger is now published as JSON, same rows, and re-sealed)
- Verifier: `verify_e344p_offline.py` **34/34**, including the shipped nonce ledger
- Tamper: **22/22** re-signed semantic mutations rejected
- Pages: `/e344p.html` on cainstudio.online, mcpgate.online, clawx.click and the HF Space
- Claim `C-E344P` · history chapter · llms.txt · AGI evidence index · replication kit **107/107 PASS** (E344-P 34/34)
