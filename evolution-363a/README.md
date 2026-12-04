# Evolution 363-A — The Self-Healing Colony

**Status: AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL.** This is a capability study over the scoped
superorganism claim (governed collective correctness under Byzantine error), not evidence of general
intelligence.

## Question

Every prior study in the superorganism line used a **static** adversary. Does the colony survive an
**adaptive** coalition that sees the learner's surviving hypothesis set and chooses its labels online —
and can a small independent anchor attribute the liars and repair a quorum that has been lost?

## Design

- E281 exact-cover learner (8 features, 3 terms × 3 literals, CAP 16,000).
- Panels: `honest3`, `p3_m1_ad`, `p3_m2_ad`, `p5_m2_ad`, `p5_m3_ad`.
- Adversary: the m colluders withhold lies until 2..32 exact covers survive, then answer with the label
  that keeps the larger half alive (deterministic late-steering).
- Arms: cost-matched `single`, `majority`, `repair` (independent truthful anchor), `repair_shared`
  (anchor repeats the coalition's observed lies — the limit).
- 12 worlds × 5 panels × 2 committed salts = **120 episodes / 480 arm decisions**, 0 model calls.
- REPAIR: up to 12 anchor samples on split rows, score every oracle by agreement, quarantine the m
  lowest scorers when the gap is ≥2, re-identify from survivors, accept on an 80-row truthful audit.

## Result

**Preregistered verdict: `SELF_HEALING_COLONY_SUPPORTED`.**

| panel | majority | REPAIR | single | shared anchor |
|---|---|---|---|---|
| honest3 | 20/24 | 20/24 | 24/24 | 0/24 |
| p3_m1_ad | 22/24 | 19/24 | 0/24 | 0/24 |
| p3_m2_ad | 0/24 | 22/24 | 0/24 | 0/24 |
| p5_m2_ad | 23/24 | 21/24 | 0/24 | 0/24 |
| p5_m3_ad | 0/24 | 22/24 | 0/24 | 0/24 |

- The quorum absorbs adaptivity (H1, H2): 22/24 and 23/24, **0 false accepts**; the majority label is
  exact on every queried row in the 2-of-3 panel.
- A lost quorum breaks (H3): 0/24 and 0/24.
- REPAIR restores both (H4): 22/24 and 22/24, **0 false accepts**, with 3.75 / 3.83 anchor queries and
  246.67 / 373.67 labels against the colony's 90 / 150 (2.7× / 2.5×).
- Attribution identifies the exact colluder set in 23/24 and 24/24 lost-quorum episodes.
- A captured anchor inverts attribution (H6): 23/24 and 24/24 inversion, 0/24 verified.
- The single is blind under a liar (0/24) but best under a fully honest panel (24/24 vs 20/24): a
  colony is insurance, not a free accuracy gain.

## Evidence

- Bundle: https://clawx.click/evidence/e363a-self-healing-colony-2026-11-26/
- Page: https://cainstudio.online/e363a.html
- OMEGA seal **OMEGA-000000388 ALLOWED**; Merkle `2d232abb…`; verifier **24/24**; tamper **18/18**.
- Tests `tests/test_e363a.py` (7 pass); replication kit **135/135 PASS**.

## Limits

Constructed exact-DNF worlds; deterministic designed adversary, not a model; the coalition shares one
policy and sees the surviving cover set; the anchor is truthful by construction (REPAIR) or repeats the
coalition's observed lies (REPAIR_SHARED); the 80-row audit and attribution sample are uniform; no
optimal adversary is claimed; rows are a design cost, not money or latency; one host; engine source
withheld; external reviewer **NOT OBTAINED**. Correctness remains conditional on an independent audit
majority (E363).
