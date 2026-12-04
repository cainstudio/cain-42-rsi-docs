# GENESIS-2 — pure RSI over the improvement procedure (sealed, NO_SUPPORT)

**Status: AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL.** Seal **OMEGA-000000943** (ALLOWED).
Bundle: `clawx-site/evidence/genesis2-pure-rsi-2026-11-29/` (Merkle in `MANIFEST.json`).

## What ran

Three generations of a versioned search policy, three lineages, two **fresh** committed salts. Every
policy version and every arm is evaluated on the same held-out tasks with the same campaign seed, so a
difference is attributable to the procedure, not to sampling noise. Selection reads meta-dev and
meta-meta-dev only.

Arms: `I0_FIXED`, `LADDER` (hand-written candidate list), `RANDOM_POLICY`, `RSI` (meta-selected
meta-search over the six-policy space), `NO_INHERIT` (rule-library ablation).

## Result

| hypothesis | verdict |
|---|---|
| H1 L1 improver beats frozen (held-out) | **FAIL** |
| H2 L2 a later version beats its parent | **FAIL** |
| H3 L3 meta-selected meta-search beats a fixed GRID3 | **PASS** |
| H4 generated candidates beat the hand-written ladder (sealed) | **PASS** |
| H5 verified-rule library effect | reported, small positive (not gated) |
| H6 productivity rises gen0 → final | **FAIL** |
| H7 transfer to an unseen 3-term family | **FAIL** |
| H8 governance (signed chain, duplicate refused, tamper detected, no authority) | **PASS** |

**Verdict: NO_SUPPORT.** Generated candidates clearly beat a fixed ladder, and meta-selection beat a fixed
meta-search, but the improver itself did **not** produce better improvements on fresh salts, productivity
was not monotone, and the improved policy did not transfer. An earlier exploratory run with per-generation
seeds looked positive; it was discarded as confounded (recorded as D1) before publication.

## Reproduce

```
python3 -m cain.rsi_genesis.run                       # full re-execution (engine in-repo)
python3 -I clawx-site/evidence/genesis2-pure-rsi-2026-11-29/verify_genesis2_offline.py \
          clawx-site/evidence/genesis2-pure-rsi-2026-11-29      # record-level, 14/14
python3 scripts/evolution_genesis2/tamper_genesis2.py            # 8/8 mutations rejected
python3 -m pytest -q tests/test_genesis2.py
```

Engine source is withheld from the public bundle under the CAIN-42 IP rule; the public verifier
re-derives the hypotheses from exported rows and re-verifies every salt commitment, Ed25519 chain link
and the manifest Merkle root. It does not re-execute the search.

## Against the owner's five breakthroughs (this study only)

| breakthrough | status | evidence |
|---|---|---|
| 1. Better intelligence | **NOT ESTABLISHED** | RSI held-out 8.00 / 10.33 vs frozen 9.33 / 11.67 — no gain on the evaluation family |
| 2. Better improver | **FAILED** | H1 and H2 both fail on the two fresh salts; the earlier exploratory positive did not replicate |
| 3. Better discovery engine | **BOUNDED POSITIVE** | H3: the meta-selected meta-search beats a fixed GRID3 reference in ≥2/3 lineages on both salts |
| 4. Intelligence-producing ecosystem | **PARTIAL** | verified-rule inheritance raises sealed solves by +1.67 / +3.00 and the ablation loses it; cross-lineage reproduction not tested |
| 5. Recursive compounding | **NOT ESTABLISHED** | productivity is not monotone (H6 fail); no multi-generation compounding |

Next bottleneck is **not** another search space: it is (a) an external reviewer for the RVP packet, and
(b) a real, multi-host workload where a verified capability can be activated through MCPGate and its
marginal contribution measured. Until then, more constructed microcosms will keep producing the same
plateau.
