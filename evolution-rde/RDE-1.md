# RDE-1 — Recursive Discovery Engine

Status line: **AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED**

Verdict: **PARTIAL**.

## Question

At an identical 256-campaign discovery budget, can an organism that can synthesise
research systems **outside its declared 64-system library** discover a system with a
higher sealed yield than the original architecture? And does a second generation —
the elimination mechanism lifted to the meta-search — improve the discovery process
further, beyond a random draw from the same space?

## Design

- Object task: 40 candidate programmes, exactly 3 genuinely beneficial, effects
  0.22/0.18/0.14 over a 0.50 base, 480 row evaluations per campaign, utility
  `+1` per true promotion and `-0.5` per false promotion.
- Declared library: the sealed LEV-E9 64 systems.
- Synthesised systems (not in the library): 8 UCB-allocation systems with a fresh
  confirmation firewall and a ranked fallback; 6 second-order systems; 8
  uniform-allocation ablations.
- Arms: `G0_DECLARED`, `G1_SYNTH`, `G2_META` (elimination lifted to the
  meta-search), `G3_SECOND`, `ABLATION`, `RANDOM`, `FROZEN`, `ORACLE`.
- Every arm spends exactly 256 development campaign evaluations. The sealed pool
  (6 families per world) is never used in selection.
- Two fresh random salts, committed by SHA-256 before the run; 80 worlds per salt
  (160 paired worlds).
- SESOI 0.10, one-sided alpha 0.05, Holm across six hypotheses, MDE reported for
  every contrast.

## Result

| Arm | Sealed yield |
|---|---|
| G0 declared 64-system search | 0.763 |
| **G1 synthesised-mechanism search** | **0.968** |
| G2 elimination lifted to the meta-search | 0.978 |
| G3 second-order mechanisms | 0.985 |
| Ablation (uniform allocation, same confirmation) | 0.747 |
| Random draw from the same extended space | 1.017 |
| Frozen baseline | 0.102 |
| Oracle (best system per sealed pool) | 1.356 |

- **H1 (G1 > G0): SUPPORTED**, +0.205, Holm p = 3.4e-13.
- **H4 (G1 > ablation): SUPPORTED**, +0.221, Holm p = 2.7e-15.
- **H2 (G2 > G1): NOT SUPPORTED**, +0.0099, MDE 0.0695.
- **H3 (G2 > random): NOT SUPPORTED**, −0.039, MDE 0.077.
- **H5 (G3 > G1): NOT SUPPORTED**, +0.0172, MDE 0.052.
- H6, H8 and H7 supported (total gain, frozen baseline, no negative transfer).

## What it establishes

1. The declared architecture saturates at ~0.76 sealed yield. A synthesised
   mechanism outside that library reaches ~0.97: a real escape.
2. The escape is caused by the allocation mechanism, not the confirmation
   firewall alone (the ablation stays at 0.747).
3. The second generation does **not** improve the discovery process, and six
   second-order mechanisms add nothing. Both are informative nulls below SESOI.
4. A random draw from the same extended space scores 1.017 — it matches or beats
   the search. The gain is the **mechanism space**, not a better search procedure.

## What it does not establish

- The UCB mechanism was authored by the research agent from a measured diagnosis
  (the declared library saturates). The CAIN runtime selected it; it did not invent
  it autonomously from a mechanism grammar. Demand 2 is therefore only partially
  addressed.
- No improvement of the discovery process is claimed; Level E remains
  **NOT ESTABLISHED**.
- The domain is a constructed microcosm, not a customer workload; the systems are
  deterministic, not LLM agents; there are two salts on one host; the verifier is
  record-level; there is no external reviewer.

## Evidence

- Bundle: `clawx-click/evidence/rde-1-recursive-discovery-2026-12-01/`
- Preregistration, engine freeze, sealed report, per-world rows, revealed salts,
  standalone verifier, tamper suite.
- Reproduce: `python3 verify_rde_offline.py <bundle>`.

## Next decisive experiment

Test whether a search procedure that allocates development families with the same
UCB/elimination mechanism it discovered at the object level can beat a random draw
from the same space, on fresh salts, with the 0.379 oracle gap as the endpoint.
