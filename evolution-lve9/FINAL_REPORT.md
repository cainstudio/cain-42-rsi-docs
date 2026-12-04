# LVE-9 — Final report

**Study:** LVE-9 · Compounding Process Organism
**Seal:** OMEGA-000001537 (ALLOWED) · **Bundle:** https://clawx.click/evidence/lve9-compounding-process-2026-12-01/
**Status:** AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL
**Verdict:** `NOT_SUPPORTED` — **Level E: NOT ESTABLISHED**

---

## 1. Canonical identifier

`LVE-9` (product namespace). The seal sequence was **1529 → 1537**; no E-number was claimed
because concurrent sessions hold those identifiers. No prior record was altered.

## 2. Baseline and environment

- Branch `evolution-79`; 563 canonical RSI records; 620 seals at audit; **0 external attestations**.
- Prior Level-E: 1 SUPPORTED (LEV-E1), 3 NOT_SUPPORTED, 1 NOT_PROVEN; RDE-1 PARTIAL.
- Binding constraint: **decision quality** — RSD-1 found 80% of 50 contrasts underpowered.
- Environment: one host, CPU only, deterministic NumPy simulation, **0 model calls, $0**.

## 3. Architecture implemented

A research process is a program over a declared operator ladder
(`and2, or2, xor2, parity3, maj5, residual, cv2, topk`). It builds a hypothesis space, scores
candidates on rows it reads, and emits a successor program. A **process patch** (one operator)
is admitted only if it raises the process's own development accuracy *and* raises sealed
accuracy on a **fresh instance of the same task types** by ≥ 0.02.

Arms: **A** frozen · **APLUS** compute-matched frozen (+480 rows/generation) · **B** random
operator from the same ladder · **C** hand-designed strong process · **D** existing CAIN
process · **E** measured acquisition · **F** E + cross-lineage inheritance · **G** F +
adversarial screening (a memorising poison patch is offered).

## 4. Generations and lineages

**6 generations × 12 lineages × 12 worlds × 2 salts = 288 paired worlds.** The process is
lineage-level (12 independent processes); the endpoint is world-level. Successor family is
fixed per world across generations, so each world's curve is within-family.

## 5. Experiments actually executed

1,728 world-cells × 8 arms = **13,824 successor runs**, plus **360 patch-search records**
(9 operators × 5 dev + confirm, per lineage-generation). Sealed accuracy is measured on 256
held-out rows per world; the process reads 96.

## 6. Measured improvement

| generation (salt 1) | A | B | C | D | E | F |
|---|---|---|---|---|---|---|
| 0 | .635 | .635 | .661 | .679 | .635 | .635 |
| 1 | .635 | .648 | .661 | .679 | **.659** | .675 |
| 5 | .635 | **.676** | .661 | **.679** | .659 | .675 |

E rises once (+0.0272, p≈0) and then **plateaus for five generations** (steps −0.0009, −0.0008,
0, 0). It never reaches B (random) or D (existing CAIN).

## 7. Matched-budget comparisons (generation 6, n = 288)

| contrast | mean | MDE80 | p | outcome |
|---|---|---|---|---|
| E − A (frozen) | **+0.0254** | 0.0107 | <1e-4 | SIGNIFICANT_BELOW_SESOI |
| E − APLUS (compute) | +0.0169 | 0.0108 | <1e-4 | SIGNIFICANT_BELOW_SESOI |
| E − B (random) | **−0.0155** | 0.0089 | <1e-4 | SIGNIFICANT_BELOW_SESOI |
| E − C (hand design) | −0.0020 | 0.0105 | ns | INFORMATIVE_NULL |
| E − D (existing CAIN) | **−0.0166** | 0.0088 | <1e-4 | SIGNIFICANT_BELOW_SESOI |
| F − E (inheritance) | +0.0080 | 0.0058 | <1e-4 | SIGNIFICANT_BELOW_SESOI |
| G − F (adversarial) | 0.0000 | 0 | ns | INFORMATIVE_NULL |

**Hypotheses: 3/9** — H4 (matches the hand design) and H9 (retention) pass; **H6 (poison)
passes**; H1, H2, H3, H5, H7, H8 fail.

## 8. Compounding

`gen1−gen0 = +0.0272` (CONFIRMED), then `−0.0009`, `−0.0008`, `0`, `0`. **No compounding.**
Level F is not approached.

## 9. Cross-domain transfer

Type 9 (threshold-of-4) was declared the non-transfer control. It scored **0.812**, because a
single literal predicts a 3-of-4 threshold at ≈0.875. **H8 failed: the control was
mis-specified.** This is reported as a design error, not a win. The study therefore tests
*near* transfer (new task types, same generator) and makes **no cross-domain claim**.

## 10. Knowledge inheritance

F inherits operators verified by other lineages: it adopted `maj5, parity3, residual, xor2`
(vs E's `or2, parity3, xor2`) and scored 0.675 vs 0.659 — **+0.0080, below the 0.05 gate**.
Inheritance accelerates convergence slightly; it does not raise the ceiling.

## 11. Adversarial evaluation (the clean positive)

A memorising poison patch was the **best development patch in 120/120 attempts** and was
**admitted 0/120 times**. The verify gate rejects a patch that fits the rows it was shown but
not a fresh instance. This is the strongest result in the study and is a genuine, if narrow,
robustness property.

## 12. Statistical analysis

Paired by world; two-sided normal approximation; SESOI 0.05 pre-registered; MDE 0.0107 at
n = 288; the study is **well powered** for the 5-point question, so the negative is decisive
rather than underpowered. All nine hypothesis outcomes and every contrast are recomputed from
the raw rows by the standalone verifier.

## 13. Resource and financial cost

- Model calls: **0**. API spend: **$0**. Weights trained: **0**.
- Successor rows: 576 per world for A; 8,256 for E (meta search included).
- Wall clock: ~140 s per full campaign (final run), plus reporting and verification.
- **Efficiency: E costs 14.3× the rows of A and returns +0.0254.** E per row 7.98e-5 vs A
  1.10e-3 — an order of magnitude *worse*. The process does not pay for itself.

## 14. Failed and blocked experiments

- **Failed (published):** the measured-acquisition process (H1–H3, H5, H7), the non-transfer
  control (H8), compounding.
- **Blocked:** external reproduction (0 attestations), a genuinely different domain (only
  near transfer is tested), and an exact compute match (APLUS is an order-of-magnitude match).

## 15. Independent verification

`verify_lve9_offline.py` imports no CAIN code, re-derives all 13,824 sealed accuracies from
the revealed salts and the exported program specs, and recomputes every mean, contrast and the
verdict: **23/23 PASS from a clean copy**. Tamper: a byte edit is rejected by the manifest; a
**re-signed semantic edit** to one sealed value is rejected by the independent re-derivation
(`0.5859 → 0.7859` caught). **External reproduction: 0.**

## 16. Public surfaces

`/lve9.html`, `/lve9-snapshot.json`, `/lve9-tamper.json` on cainstudio.online, mcpgate.online,
clawx.click and the HF Space; homepage block `#lve9-front` (pinned by cron because concurrent
publishers rewrite `index.html` every minute); claim `C-LVE9`; **SQ03 / SQ05 / SQ07** carry
LVE-9 as related evidence without displacing their headline; `rsi-record.json` and `llms.txt`
updated on all roots.

## 17. All 15 squares (unchanged unless named)

SQ01–SQ15 keep their canonical headline records. LVE-9 touches **SQ03 (Level-E)**, **SQ05
(discovery method)** and **SQ07 (decidability)** as *related* evidence, with the negative
stated. No square was upgraded. No victory styling was applied.

## 18. Governance

No production trust boundary, signing key, policy or verifier was modified. The study ran in
an isolated namespace; the evidence bundle is signed with a study key; the seal certifies
re-verification, not truth. AGENT PROPOSES → CAIN DECIDES → MCPGATE ENFORCES → SYSTEM
EXECUTES → EVIDENCE REMEMBERS was not bypassed.

## 19. Remaining limitations

Constructed boolean families; operator ladder declared (the organism selects and composes, it
does not invent primitives); near transfer only; one host; two salts; the compute control is an
order-of-magnitude match; the non-transfer control was mis-specified; no external reviewer.

## 20. What this establishes, precisely

- **Established:** a process can acquire operators from its own measured failures, and its
  successors improve (+0.0254, decisive at MDE 0.0107). A verify gate rejects a memorising
  poison 120/120. Inheritance transfers operators across lineages.
- **Not established:** that the improvement is *material* (it is half the SESOI), that it
  beats compute, that it beats random acquisition, that it beats the existing CAIN process,
  that it compounds, or that it transfers across domains.
- **The diagnosis:** the gate's 0.02 verify threshold on 48 rows under-admits type-specific
  operators; a random walk keeps adding them and wins. This is the next experiment.

## 21. Highest-value next research questions

1. **Gate calibration:** replace the fixed 0.02 threshold with a paired, per-type test that
   admits an operator when its effect on *its own* type is positive (this is the measured
   failure mode).
2. **Random-walk baseline as a first-class arm:** if a random operator walk is this strong,
   the burden of proof shifts to any "measured" policy.
3. **A genuinely different domain** (not a threshold of the same features) for transfer.
4. **Exact compute matching** with per-world accounting of the meta search.
5. **External reviewer** for the poison-rejection result, which is the one clean positive.

## 22. Evidence index

- Bundle: `clawx-site/evidence/lve9-compounding-process-2026-12-01/`
- Preregistration, engine freeze, salt commitment/reveal, rows, report, tamper results, verifier.
- `artifacts/lve9/v1/` preserves the earlier complete run (same verdict).
- Seal: `OMEGA-000001537` · Merkle root in `MERKLE_ROOT.txt` · key in `KEYS/public.pem`.

---

# Addendum — LVE-10 (gate calibration), seal OMEGA-000001545

LVE-9 diagnosed pooled admission as the cause of its loss to random. LVE-10 held the world,
ladder, generations, lineages and successor budget fixed and changed **only** the admission
rule: `EOLD` (LVE-9 pooled), `EPAIR` (paired per-type z ≥ 1.64), `EBEST` (largest single-type
gain ≥ 0.05). Controls: A frozen, B random, D existing CAIN.

**Result: `NOT_SUPPORTED`, 2/6 hypotheses, 288 paired worlds, MDE 0.0112.**

| generation 6 | mean | outcome |
|---|---|---|
| EBEST − random | −0.0037 | informative null |
| EBEST − existing CAIN | −0.0036 | informative null |
| EBEST − frozen | +0.0277 | significant, below SESOI |
| EPAIR − EOLD | −0.0077 | paired gate is too strict |

All three rules converge to **≈0.667**, exactly the existing CAIN process; random reaches
**0.668**. EBEST adopts every useful operator (`maj5, or2, parity3, residual, xor2`) and still
does not pass the existing process or random.

**The diagnosis is now sharper:** the LVE-9 loss was **not** the gate's pooling. The successor
types need only a handful of the declared operators, so the **operator ladder is exhausted by
generation 4**. The next lever is **operator supply** (a new primitive that makes a successor
type expressible), not a better selection rule. This is consistent with RDE-1 (a synthesised
mechanism helped once, then random matched it) and with the repo-wide bottleneck
"mechanism supply".

- Bundle: `clawx-site/evidence/lve10-gate-calibration-2026-12-01/`
- Verifier: 22/22 from a clean copy; seal `OMEGA-000001545` ALLOWED
- Public: `/lve10.html`, `/lve10-snapshot.json` on all four surfaces; claim `C-LVE10`;
  SQ03/SQ05/SQ07 related evidence; homepage block `#lve10-front`
- Cost: 0 model calls, $0, ~120 s

**Level E remains NOT ESTABLISHED.** Two preregistered negatives now bound the claim: the
measured process improves over frozen by ~2.5 points (real but immaterial), loses to random,
loses to the existing CAIN process, and does not compound. The honest next experiment is a
**new operator that adds expressiveness**, with random and existing-CAIN controls.
