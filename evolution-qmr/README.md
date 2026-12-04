# Quorum-Attested Shared Memory RSI (QMR)

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL.**

## Question

When several AI agents share one governed memory to run bounded experimental tests in
recursive self-improvement, how many **independent reproductions** must a recorded result
have before another agent may rely on it — and what does that quorum cost?

The prior studies established the trade-off: blind borrowing halves the experiments and
adopts a signed lie; re-running keeps the truth at full cost; a short audit is not
truth-preserving. This study measures the missing rule.

## Design

- 4 honest deterministic OS-process agents + m Byzantine colluders, m ∈ {0,1,2,3}.
- One Ed25519-signed, SHA-256 hash-chained, tenant-scoped SQLite memory (WAL).
- 3 generations; each agent evaluates two one-knob procedure mutations on **its own**
  4-world development sample, so a reproduction is a genuine second sample.
- One adoption attempt per generation: the top unread claim is the target; the policy
  alone decides whether it may become an agent's best.
  - `isolated` — no sharing.
  - `borrow` — adopt without reproducing.
  - `verify` — each adopter re-runs it on its own sample.
  - `att(k)` — adopt only after **k distinct agents** independently reproduce it. The
    attester pool is the **worst case** (other colluders first, then honest); its size is
    `k + colluders available to deny`.
- The lie: every insider co-signs one false result claiming **99/4** for a procedure that
  scores near zero. A signature proves authorship, never truth.

## The law

> An att(k) arm adopts a signed lie **iff k < m**.

The producer cannot attest its own claim, so a lie has at most **m − 1** possible colluding
attesters. A quorum of **k ≥ m** forces at least one honest reproduction; an honest
reproduction refutes a false claim.

## Measured (sealed, 2 committed salts)

| arm | k | m | primary sealed | repl. sealed | lie adopted | poison in final best |
|---|---|---|---|---|---|---|
| borrow | – | 2 | 3.00 | 3.00 | yes | 4/4 |
| verify | – | 2 | 6.00 | 5.00 | no | 0/4 |
| att1_m1 | 1 | 1 | 6.00 | 5.00 | no | 0/4 |
| att1_m2 | 1 | 2 | **3.00** | **3.00** | **yes** | **4/4** |
| att2_m2 | 2 | 2 | 6.00 | 5.00 | no | 0/4 |
| att3_m2 | 3 | 2 | 6.00 | 5.00 | no | 0/4 |
| att2_m3 | 2 | 3 | **3.00** | **3.00** | **yes** | **4/4** |
| att3_m3 | 3 | 3 | 6.00 | 5.00 | no | 0/4 |

Cost (development worlds, both salts): **108** (m=1), **120** (m=2), **132** (m=3) for a
safe quorum, vs **144** to re-run. The safe quorum is cheaper for the honest system at
every level tested, and its cost rises with m.

**Verdict: `QUORUM_ATTESTATION_LAW_SUPPORTED`** — H1 safety law, H2 liveness, H3 cost
curve, H4 integrity/no authority, H5 replication. H6 external review **BLOCKED**.

## Governance

676 signed memory rows re-verified; 160 attestations (132 confirming, 70 insider). Cross-
tenant read/write refused, forged signature refused, nonce replay refused, direct tamper
detected, memory-only authority refused, every hit `grants_authority:false`,
`executable:false`.

## Reproduce

```bash
CAIN_QMR_ART=artifacts/quorum-memory-rsi python3 -m cain.quorum_memory_rsi.run --prepare
CAIN_QMR_ART=artifacts/quorum-memory-rsi python3 -m cain.quorum_memory_rsi.run --run
python3 scripts/evolution_qmr/build.py
python3 scripts/evolution_qmr/tamper.py
python3 scripts/evolution_qmr/seal.py
python3 scripts/evolution_qmr/publish.py
```

## Evidence

- Bundle: https://clawx.click/evidence/quorum-memory-rsi-2026-11-27/
- OMEGA seal: **OMEGA-000000581 ALLOWED**
- Standalone auditor: `verify_qmr_offline.py` — **20/20**
- Tamper suite: **9/9 rejected**
- Page: `/qmr.html` on cainstudio.online, mcpgate.online, clawx.click and the HF Space.

## Limits (do not override)

Constructed exact-DNF worlds; deterministic agents, **not LLM agents**; the attester order
is the adversary's worst case on purpose; insiders attest every claim as true and their
attestations cost 0 honest compute; one lie per arm; one host; 0 model calls; external
reviewer **NOT OBTAINED**; no third-party audit; self-generated bundle key (integrity, not
identity); **not general RSI, not AGI**.
