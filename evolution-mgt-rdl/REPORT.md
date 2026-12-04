# Supremacy cycle — MGT-1 and RDL-1 (2026-12-01)

**Status: AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

Two sealed studies this cycle. One is a capability-relevant repair of the line's own evaluation
rule (MGT-1). One is the measured answer to the "100 recursive levels" question (RDL-1). Both are
public on cainstudio.online, mcpgate.online, clawx.click and the Hugging Face Space, and both are
attached to the 15-square evidence instrument.

---

## 1. MGT-1 — the materiality gate (OMEGA-000001333, `MATERIALITY_GATE_REPAIRED`)

**Question.** CSP-3 (OMEGA-000001072) concluded that at δ = 0.10 — the declared SESOI — no arm
could separate a real improvement from noise. That conclusion was read as a *boundary of the
phenomenon*. But CTD's promotion rule is `est − ZB·se > SESOI`, which tests *"is the improvement
**more** than material?"*. An effect exactly at the margin can essentially never pass it. So the
boundary may have been a property of the question, not the effect.

**Design.** Gate-only ablation. Worlds, selection phase, estimator and budget are identical across
arms; only the promotion rule changes. Six arms: `old` (imported CTD rule), `material` (single look
at the cap, `est ≥ SESOI` **and** family-wise lower bound > 0, control-variate SE), `material_guard`
(same, SE floored at the raw sample SE), `material_level` (same gate, raw mean — the
"is the lever the estimator?" control), `material_naive` (corrected threshold applied at every look
with no multiplicity control — the anti-conservative control), `oracle`.
Ten regimes: contrast and common-mode at δ ∈ {0.05, 0.10, 0.15, 0.20}, plus two null worlds.
40 worlds per cell, 2 committed salts, cap 4,800 evaluations, 0 model calls.

**Result (sealed).**

| δ = 0.10 | salt 1 | salt 2 |
|---|---|---|
| old gate, contrast | 0.10 / 3 | 0.12 / 3 |
| **guarded gate, contrast** | **1.25 / 3** | **1.23 / 3** |
| old gate, common | 0.10 / 3 | 0.20 / 3 |
| **guarded gate, common** | **1.05 / 3** | **1.30 / 3** |
| paired gain | **+1.05** (CONFIRMED) | **+1.10** (CONFIRMED) |
| MDE (80%) | 0.27 | 0.28 |
| false promotions / world at δ=0.10 | 0.10 | 0.05 |
| false promotions / world, nulls | 0.05 | 0.00 |

- **20/20 gated hypotheses** on both salts.
- The same corrected gate on the **raw mean** also beats the old gate (+1.15 / +1.25), so the lever
  is the *test*, not the estimator.
- At δ = 0.05 (half the SESOI) the guard finds 0.33 / 0.17 of 3 — it screens, it does not promote
  everything.
- The naive repeated-look version is anti-conservative on the contrast null (1.25 / 0.88 false per
  world) — which is *why* the repaired gate is evaluated once at the cap.
- Budget-neutral at the SESOI; no arm exceeds the cap.

**What it establishes.** CSP-3's boundary was produced by the gate's null hypothesis. The line had
been asking a stronger question than it meant to ask.

**What it does not establish.** The gate does **not** certify δ ≥ SESOI: an effect exactly at the
margin passes a point-estimate screen about half the time. That is the honest ceiling of a
practical-significance test, and it is stated on the page, in the bundle and in the claim.

**Why it counts as evaluator evolution (Level 4).** The correction is to the *measurement and
promotion machinery*, not to the optimiser. No allocation, estimator or world changed; the
capability movement comes entirely from fixing how the system decides that an improvement counts.

- Bundle: <https://clawx.click/evidence/mgt-materiality-gate-2026-12-01/>
- Page: <https://cainstudio.online/mgt.html> · snapshot `/mgt-snapshot.json`
- Verifier 21/21 from a clean copy; tamper 9/9 rejected (row, hypothesis, prereg, verdict, primary,
  salt, decidability, manifest hash, signature).
- Pilot disclosed inside the preregistration (two non-sealed salts, 6 worlds/cell; set the paired
  SESOI at 0.75, motivated the variance guard and the contrast-null form of H9).

---

## 2. RDL-1 — the depth ladder (OMEGA-000001338, `DEPTH_SATURATES_AT_LADDER_SIZE`)

**Question.** The owner asked for a 100-level nested RSI architecture. A recursion level is
functional only if it can **add a mechanism the level below did not have**. This line discovered
three, in order: the control variate (SIA-6), the materiality gate (MGT-1), the variance guard
(MGT-1).

**Design.** A depth-d improver runs d greedy forward-selection steps on a development split
(12 worlds × 6 regimes), committing at each step only if the addition improves dev. It never sees
the held-out split (12 worlds × 6 regimes, 2 salts). Depth 0 is the base improver. Depth is capped
only by the ladder; depths 4…100 are reported too.

**Result (sealed).** Held-out capability of 3:

| depth | salt 1 | salt 2 |
|---|---|---|
| 0 (base) | 1.667 | 1.819 |
| 1 (+ control variate) | 1.667 | 1.819 |
| 2 (+ materiality gate) | **2.236** | **2.278** |
| 3 (+ variance guard) | 2.236 | 2.278 |
| 4 … 100 | identical to depth 3 | identical to depth 3 |
| oracle | 2.361 | 2.250 |

- 9/9 hypotheses; the selected state is `['material']` on both salts (the control variate did not
  pay on this regime set at this budget; the guard adds soundness, not capability).
- **The 100-level claim, answered honestly:** 100 nested levels over a three-mechanism ladder are
  **3 functional levels and 97 identity wrappers**. That is a measured identity, verified for every
  depth from 4 to 100, not a rhetorical concession.
- A 100-level architecture with 100 *functionally distinct* levels would require 100 distinct
  mechanisms. This work does not demonstrate that and does not claim it.

- Bundle: <https://clawx.click/evidence/rdl-depth-ladder-2026-12-01/>
- Page: <https://cainstudio.online/rdl.html> · snapshot `/rdl-snapshot.json`
- Verifier 230/230 from a clean copy; tamper 8/8 rejected.

---

## 3. What changed on the public surfaces

- **15 squares preserved**, each now carrying an `instrument` block: capability, experiment id,
  baseline, latest, improvement, replication, lineages, cross-lineage flag, plateau, verification,
  last-verified timestamp, and the evidence link. Values are derived from the existing sealed
  records; no number is invented.
- **SQ07** (the decidability / evaluator square) now carries both `materiality_gate` (MGT-1) and
  `depth_ladder` (RDL-1) alongside its 80.0% headline. Its plateau line now states the measured
  functional-depth bound.
- Top-level `depth_ladder` summary added to every `rsi-squares.json` (four copies).
- Homepage blocks `#mgt-front` and `#rdl-front` on cainstudio.online, mcpgate.online, clawx.click and
  the Hugging Face Space, with per-minute idempotent pins so they survive concurrent rewrites.
- Claims `C-MGT1` and `C-RDL1`, changelog blocks on all nine changelog pages + HF, pages and
  snapshots on all four surfaces.

## 4. What did not happen (and is not claimed)

- **No 100 functionally distinct levels.** The measured bound is the ladder size (3). Building more
  would require new mechanisms, not more wrappers.
- **No new architecture beyond the ladder.** Hierarchical, multi-branch, cross-lineage and
  architecture-discovery variants were **not** run in this cycle; the only depth result is over the
  existing three mechanisms.
- **No external review.** 0 attestations. The reviewer kit and the open call remain outstanding.
- **No model calls.** Both studies are deterministic; $0 API spend.
- **No AGI claim.** AGI: NOT ESTABLISHED. RSI: EXPERIMENTAL.

## 5. The bottleneck this cycle identified

The binding constraint on RSI in this substrate is **the size and quality of the mechanism ladder**,
not the depth of the nesting. Depth buys a measured +0.42 to +0.57 of 3 (depth 0 → 2) and then
nothing. Extending RSI past that point requires *new mechanisms*, which is a research programme —
the honest next cycle is either (a) a mechanism-invention loop with an independent evaluator, or
(b) a real external reviewer, which the record still lacks.

---

## 4. MAL-1 — mechanism acquisition (OMEGA-000001345, `MECHANISM_LIBRARY_RAISES_FUNCTIONAL_DEPTH`, 11/11)

**Question.** RDL-1 bounded functional recursion depth by the number of mechanisms with independent
marginal value (3 mechanisms → depth 2–3). Does the bound move when the declared library grows?

**Design.** Six declared mechanisms (control variate, materiality gate, SE guard, Student-t
quantile, shrinkage, precision-targeted abandonment). Depth d = d greedy forward-selection steps on
a development split; the improver never sees held-out worlds. 2 salts × 6 regimes × (12 dev + 12
test) worlds, matched 4,800-evaluation cap, 0 model calls.

**Result.** Held-out capability of 3: **1.03 → 2.46** (salt 1) and **0.81 → 2.53** (salt 2).
Functional depth **4**. Marginal held-out gain per admission (salt 1): +0.32, +1.07, 0, 0, 0, +0.33.
At least one mechanism admitted on dev is **redundant** on held-out data. Verifier 254/254; tamper
8/8. Depths 7…100 are identity wrappers by construction.

**What it establishes.** The depth bound is a property of the mechanism library, not of the
nesting. Depth grows only when a new mechanism independently changes the outcome.

## 5. LRL-1 — the lineage relay (OMEGA-000001365, `CROSS_LINEAGE_RELAY_SUPPORTED`, 12/12)

**Question.** Can a capability discovered by lineage A cross through a governed record, be
re-executed by lineage B, and let B produce a further capability that neither could reach alone?

**Design.** Truth-table substrate (256 inputs). A's alphabet has XOR-shift; B's does not, so
alpha = x XOR (x>>1) is outside B's closure (computed, not assumed: closure recorded). B reads the
recorded program and its specification, re-executes it on all 256 rows, adopts it only on an exact
match, discovers beta = alpha AND 0xAA, which requires alpha. A re-executes beta and discovers
gamma = beta OR 0x55. Arms: ISOLATED, NOINHERIT, RELAY, POISON. 2 salts.

**Result.** Chain reached — relay **3/3** on both salts; isolated **1/3**; record present but not
adoptable **1/3**; poisoned program **1/3** with a typed `SPEC_MISMATCH` refusal and nothing wrong
verified. Verifier 37/37; tamper 8/8.

**What it establishes.** A discovery can move between independent lineages, is re-executed rather
than trusted, and enables a capability the receiving lineage cannot express alone. It does **not**
establish transfer between genuinely different *domains*, nor a three-way lineage merge.

## 6. Cycle ledger vs the owner's ten demands

| demand | status | evidence |
|---|---|---|
| 1. every past result as a launchpad | partial | MGT-1 was designed directly from CSP-3's published boundary; RDL→MAL is a deliberate follow-up chain |
| 2. break the Level E barrier | **not done** | no experiment this cycle measures "a better improver produces better subsequent improvers" at matched budget with an independent control |
| 3. deeper functional recursion | measured to 4 | RDL-1 (3 mechanisms → 2–3), MAL-1 (6 mechanisms → 4); 20/50/100 functional levels not demonstrated |
| 4. better discovery engine | partial | MGT-1 repairs the promotion test; MAL-1 measures which mechanisms actually help |
| 5. RL-2D replication | **not done here** | RL-2D is another session's record; this cycle did not re-run it |
| 6. break plateaus | partial (explained) | the plateau is located: mechanism supply, not depth or allocation (RDL-1, MAL-1) |
| 7. strengthen the 15 chambers | done | `instrument` on all 15; SQ07 carries four study blocks; builder emits them so rewrites cannot drop them |
| 8. efficiency | measured | 0 model calls, $0 API; MAL-1 6 mechanisms at a 4,800 cap; the redundancy measurement removes useless admissions |
| 9. publish everywhere | done | pages, snapshots, claims, changelogs, llms, homepage blocks on three domains + HF; all four seals ALLOWED |
| 10. generational inheritance | partial | LRL-1 shows a verified capability enabling the next one across lineages; no multi-generation compounding curve |

## 7. The bottleneck, stated once

Functional recursion depth in this substrate is **the number of mechanisms that independently change
the held-out outcome** (4 with a 6-mechanism library; 97 of 100 printed levels were identity
wrappers). To reach 20, 50 or 100 *functional* levels, the organism must invent or acquire 20, 50 or
100 such mechanisms — and MAL-1 shows that a declared mechanism can be admitted on development data
and still be redundant. That is the research programme; more nesting is not a substitute.

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL.**
