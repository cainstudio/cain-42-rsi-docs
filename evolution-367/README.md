# Evolution 367 — The Fallible Anchor Quorum

**Status: AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL.** A capability study over the scoped superorganism
claim (governed collective correctness under Byzantine error), not evidence of general intelligence.

## Question

E363-A repairs a lost data quorum with a *truthful* anchor and names the anchor as its new dependency.
Does the repair survive when the anchor is itself a colony with liars? Does the same `n > 2m` law govern
the repair layer?

## Design

- Data panels: `honest3`, `p3_m2_ad` (2-of-3, two adaptive colluders), `p5_m3_ad` (3-of-5, three).
- Anchor modes: `A1` one truthful; `A3_1` 2-of-3, one independent liar; `A3_2` 2-of-3, two colluders;
  `A5_2` 3-of-5, two colluders; `A5_3` 3-of-5, three colluders.
- 12 worlds × 2 committed salts × 3 data panels = **72 episodes**; 5 anchor modes per episode =
  **360 repair decisions**; 0 model calls.
- Anchor liars share one static 20% mask, independent of the data coalition. Repair = split-row
  attribution, quarantine the m lowest scorers, re-identify from survivors, 80-row anchor audit.

## Result

**Preregistered verdict: `FALLIBLE_ANCHOR_QUORUM_SUPPORTED`.**

| data panel | colony | A1 | A3_1 | A3_2 | A5_2 | A5_3 |
|---|---|---|---|---|---|---|
| honest3 | 21/24 | 21/24 | 21/24 | 0/24 | 21/24 | 0/24 |
| p3_m2_ad | 0/24 | 21/24 | 23/24 | 0/24 | 23/24 | 0/24 |
| p5_m3_ad | 0/24 | 21/24 | 19/24 | 0/24 | 22/24 | 0/24 |

- The repair layer obeys the same law: `n_a > 2m_a` repairs, `n_a <= 2m_a` does not.
- **0 false accepts** across all 360 repair decisions. A lost anchor quorum fails **closed**: its 20%
  audit lies reject correct claims, so the failure is liveness, not soundness.
- Attribution still often finds the data colluders under A3_2 (20/24 and 18/24); the broken layer is
  the audit.
- Cost: A1 249.67 / 374.08 labels; A3_1 418.58 / 540.58; A5_2 587.29 / 707.92, against the colony's
  88.5 / 150.62. Anchor reads at most 20.42.
- Replication repeats: A1 11/10, A3_1 11/10, A5_2 11/10, A3_2 0/0.

## Evidence

- Bundle: https://clawx.click/evidence/e367-fallible-anchor-quorum-2026-11-26/
- Page: https://cainstudio.online/e367.html
- **OMEGA-000000392 ALLOWED** · Merkle `356fdc88…` · verifier **24/24** · tamper **18/18**.
- Tests `tests/test_e367.py` (8 pass); replication kit updated.

## Limits

Constructed exact-DNF worlds; designed data coalition, not a model; static 20% anchor liars independent
of the data coalition; the anchor majority is the reference; uniform audit/attribution sample; no
optimal adversary; rows are a design cost, not money or latency; one host; engine source withheld;
external reviewer **NOT OBTAINED**. The anchor's honest majority must also fail independently (E366);
E367 does not model a shared honest-error channel. Correctness is conditional on an independent majority
at every layer: data, anchor and audit.
