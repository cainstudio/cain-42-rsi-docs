# E126.b Phase 0 — Forensic Baseline and Evidence Reconciliation

**Date:** 2026-11-21 · **Entity:** FIRME AI CORPORATION · **System:** CAIN-42
**Current HEAD before E126.b:** `e7d18eae4` (E126.a)
**AGI status:** **NOT ESTABLISHED / NOT ACHIEVED**

## 1. Repository, branches and deployed source

| Surface | Source | Status |
|---|---|---|
| CAIN Studio | `platform-gateway/frontend/index.html` | local source updated by E126.a; live deployment not performed |
| MCPGate | `platform-gateway/frontend/mcpgate_home.html` | local source updated; live deployment not performed |
| ClawX | `clawx-site/index.html` | local source updated; live deployment not performed |
| Hugging Face Space | `~/.cache/huggingface/hub/spaces--vicentenoriega--CAIN-42` | cached snapshot exists; **no E126/E126.a push credential; NOT DEPLOYED** |

E126 bundles are at:
- `clawx-site/evidence/e126-emergent-intelligence-2026-11-21/`
- `clawx-site/evidence/e126a-unified-evidence-frontpage-2026-11-21/`
- Studio proof mirrors under `platform-gateway/frontend/proof/bundle/`.

## 2. Verifier and test baseline

| Item | Result |
|---|---|
| E126 bundle verifier | **66/66 PASS** |
| E126.a bundle verifier | **140/140 PASS** |
| E126 + E126.a tests | **19 passed** |
| E125 bundle verifier | **81/81 PASS** |
| Browser/Lighthouse/screenshots | **BLOCKED** — no desktop browser connected |
| Production deployment | **BLOCKED** — no authorized deployment performed |

## 3. Reconciliation of the required E126 findings

### Persistent learning — 69.6% vs 83.3% no-memory
**Cause:** the E126 pool used a **one-transition compatibility test** and trusted models too quickly.
Wrong or partially fitted rules were reused across task boundaries; the pool hurt cybersecurity
(0.18) and data (0.00). The result is a real **FAIL**, not a memory-storage success.

### Novel environments — 87.0% vs 78.0% retrieval
Full 87/100 vs retrieval 78/100, exact McNemar **p=0.0636** — the preregistered H1 was **not met**.
Full vs E125 engine 61/100 was **p=3e-8**. The improvement over E125 is real; the retrieval threshold
is not. The E126 first screens label this **PARTIAL**.

### Causal intervention selection
Active MAE **0.0127**, random **0.0002**, passive **0.0624**. Active did not beat random. The
E126 active rule was a one-step entropy score with a coverage penalty, not a proper expected
information gain over the posterior predictive. Counterfactual prediction was implemented and
scored (active 0.0191 vs passive 0.1120), but random was better. **FAIL** for active selection;
**PASS** for implementing and scoring counterfactuals.

### Cross-domain transfer
40 positive + 40 harmful pathways. Applied positive transfer **92.75%** vs from-scratch **79.0%**,
paired **+12.5 points, p=3e-12**; **0/40 false accepts**; 31/40 harmful rejected. **PASS**, with
20/40 positive pathways rejected by the conservative gate.

### Autonomous scientific discovery
**8 cycles**, 7 accepted, 1 rejected, 5 director-preferred hypotheses rejected, 8/8 independently
reimplemented, **2 independent reproductions** (E125 B+C and E126 environment). **PASS**, but
constructed cycles and same-team.

### Governed execution
Three OS processes, independent keys, 8 protocol tests, **1 authorized effect, 0 unauthorized,
0 post-fence**, ledger chain valid. **PASS on loopback, one host** — not multi-host.

## 4. Mission reconciliation

| Evolution | Status |
|---|---|
| E120 6h/12h | historical status was PARTIAL/RUNNING at publication; not a completed 6h proof |
| E123 G11 (12h) | **BLOCKED** before the E124 run |
| E124 12h | elapsed 43,210.59 s and journal verified; productive diversity PARTIAL |
| E126 mission | **903.67 s**, 10,197 tasks, 8,517 productive, **1,680 errors**, 0 repeats; PARTIAL, not 6h |

No public page may call a 900-second run six hours.

## 5. Benchmark and historical records

- SWE-bench official report union: **89 reports, 257 unique resolved / 500**, rank 75 in the public
  table snapshot. **Not an official leaderboard submission.**
- E124.1 evidence snapshot **189/486, rank 110** is a **stale 05:14 snapshot**.
- E127-A 0.995 was dissolved by E127-B **0.98 vs 0.975, p=1.0** → **GAIN_WAS_COMPUTE**.
- 48-hour soak: the 2026-11-15 PBFT safety incident (conflicting quorum certificates on
  `cain-mr-02`) means it must not be claimed as passed; cluster quarantined for customer anchoring.
- AGI/Proto-VAGI taglines always carry **AGI NOT ACHIEVED**.

## 6. Authoritative evidence registry

`cain/evidence/public_registry/e126a_registry.json` (21 records) is the current canonical registry.
E126.b will extend it additively with E126.b experiment IDs. Scientific status and integrity status
remain separate. No historical result is deleted; supersession is recorded.

## 7. What must change in E126.b

1. Continual learning must beat no-memory under a preregistered, held-out test — or be published
   as another failure.
2. Causal selection must use proper expected information gain and beat random, or be published as
   a failure.
3. Novel-environment H1 must be tested on a fresh seed with enough power, without leakage.
4. Metacognitive calibration must be measured, not asserted.
5. Every public status must come from the registry.
6. HF deployment and live production must be labelled BLOCKED if not actually performed.

## 8. Risks

- Reusing E126 code without fixing the compatibility test would repeat the same failure.
- Increasing compute to win a benchmark would be a confound; budgets must be matched.
- A new seed must not be selected after peeking at results.
- The E126.b public page must not silently upgrade E126 PARTIAL/FAIL results.
