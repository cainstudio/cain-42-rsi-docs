# LER-1 — Level-E replication and repair discovery

**Status:** AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED
**Verdict:** `REPAIR_SUSTAINS_DISCOVERY_FAILS` (6/16 hypotheses)
**Seal:** OMEGA-000001534 (ALLOWED) · Merkle `e5aed052387ffa7165adaff0c474bd29f3e1b32de19aeb1312f25362226038d6`
**Bundle:** https://clawx.click/evidence/ler1-level-e-replication-2026-12-01/
**Page:** https://cainstudio.online/ler1.html · https://mcpgate.online/ler1.html · https://clawx.click/ler1.html
**Cost:** 0 model calls · $0 API · 1 host · 2 committed salts · 12 lineages per salt · 6 generations

## 1. Question

LEV-E1 reported that repairing the promotion rule — a materiality guard **supplied by the
experimenter** — made a research process inherit true components and solve a held-out
next-generation task. Two objections decide whether that is RSI:

1. **Replication** — does the effect survive six generations, twelve independent lineages and two
   committed salts at a matched per-generation budget?
2. **Discovery** — can the organism *discover* that repair from its own confirmed outcomes, rather
   than being handed it?

## 2. Design

Constructed single-factor world (SIA-6 / MGT-1): 40 candidates, 3 true components at exactly the
declared SESOI (0.10), 4,800 evaluations per generation, contrast and common nuisance alternating.
Every promotion is re-measured on 60 fresh rows; the evaluator's true vector scores the endpoint.
The primary endpoint is the **cumulative number of true components inherited over six generations**
(0–18). Contrasts are paired within a lineage (12 per salt).

Arms: FROZEN (pre-repair gate), SUPPLIED (LEV-E1 materiality guard), RANDOM (one gate per
generation), DISCOVERED (UCB1 over the declared gate library, seeded on the supplied gate, reward =
net verified yield, 10% of each campaign budget reserved for the re-measurement), PAIRED
(generation 1 spends the whole budget on a paired pilot of four gates), ORACLE (best gate per
generation by true net yield).

## 3. Result

| arm | salt 1 | salt 2 | generation 1 → 6 (mean) |
|---|---|---|---|
| FROZEN | 0.17 | 0.00 | 0.00 → 0.00 |
| **SUPPLIED** | **7.67** | **6.83** | 1.25 → 1.33 |
| RANDOM | 6.25 | 5.83 | 0.92 → 0.79 |
| DISCOVERED | 5.25 | 3.83 | 1.33 → 1.25 |
| PAIRED | 0.83 | 1.50 | 0.13 → 0.25 |
| ORACLE | 7.25 | 7.08 | 1.25 → 1.33 |

- **H1 replication:** SUPPLIED − FROZEN = **+7.50 / +6.83**, CONFIRMED on both salts.
- **H2 non-inferiority:** DISCOVERED − SUPPLIED = **−2.42 / −3.00**, NEGATIVE on both.
- **H3 discovery beats supplied:** fails on both.
- **H4 repair beats random:** +1.42 (CONFIRMED) / +1.00 (underpowered).
- **H5 compounding:** generation 6 (1.33) − generation 1 (1.25) = **+0.08**, below the +0.5 gate.
- **H6 downstream pair-capable generations:** 0.375 / 0.306 vs 0.014 / 0.000, PASS.
- **H7 oracle headroom:** ORACLE − SUPPLIED = −0.42 / +0.25, so **no headroom** to discover.
- **H8 paired discovery:** −6.83 / −5.33, NEGATIVE.

## 4. What this establishes

1. The component-inheritance repair is **real and replicates** across six generations and twelve
   independent lineages per salt.
2. The repair is **supplied, not discovered**. Both autonomous discovery procedures lose to it, and
   because the supplied gate is at the oracle ceiling there is nothing better to discover.
3. The gain **does not compound**. It sustains ~1.1 true components per generation and plateaus.
4. The downstream capability is real: pair-capable generations rise from ~0.01 to ~0.34.

**Level E remains NOT ESTABLISHED.** A process improvement that produces better successors exists,
but it was designed by the experimenter. The organism did not discover it, and its own discovery
procedures cost more than the repair earns at this budget.

## 5. Verification

- Preregistration frozen before the sealed run; salt commitment published before the run and salts
  revealed after it.
- Standalone verifier `verify_ler1_offline.py`: **23/23** checks (recomputes every aggregate,
  contrast, hypothesis, verdict, salt commitment, manifest signature and Merkle root).
- Tamper suite: **13/13** mutations rejected.
- Two salts, 12 lineages each, six generations, identical per-generation budget.
- 0 model calls, $0 API, no weights trained.

## 6. Limits (see LIMITATIONS.md in the bundle)

Constructed world; operator-declared gate library; the supplied repair is human-designed; the proxy
is a 60-row re-measurement; the discovery arm pays a 10% budget reserve; one host; no independent
reviewer; the engine source is withheld and the public verifier is record-level.

## 7. Next decisive experiment

The economic question: does **any** paired meta-experiment powerful enough to identify the repair
cost less than the repair earns? If not, the repair must be supplied, and Level E cannot be reached
by learning the evaluation rule from these outcomes alone. The next cycle should estimate that
cost curve directly and, only if it is favourable, run a multi-generation discovery campaign with
the meta-cost charged.

## 8. Publication

- Page + snapshot on cainstudio.online, mcpgate.online, clawx.click and the Hugging Face Space.
- Homepage block `#ler1-front` (data-seal 1534) on the three domains, re-inserted every minute
  against concurrent publishers.
- **SQ03 (Level-E RSI evidence)** now reports LER-1: `0.17→7.67 · discovery −2.4`, status PARTIAL.
- **SQ04 (Compounding research)** carries LER-1 as a related record: no compounding (+0.08).
- Changelog, llms.txt and the AGI evidence index carry LER-1.
- Public check: `/ler1.html`, `/ler1-snapshot.json` and `/rsi-squares.json` return 200 on all four
  surfaces; SQ03 resolves to the sealed bundle.
