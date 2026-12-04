# Evolution 372-A — Source Independence vs the World

**Status: AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL.** A capability + limit study over the scoped
superorganism claim, not evidence of general intelligence.

## Question

E371-A confirmed that a common-mode fault defeats stacked quorums. What kind of independence **can** be
bought? Does an independent source repair a source-specific fault, and does it still fail on a fault in
the world?

## Design

- Data panels: `p3_m2_ad` (2-of-3, two adaptive colluders), `p5_m3_ad` (3-of-5, three).
- Faults: `NONE`; `SOURCE_5` (only the data source is corrupted on 5% of rows); `WORLD_5` (the world
  itself flips 5%, both sources see it); `ANCHOR_SOURCE_5` (only the anchor source is corrupted).
- Mechanism **FAILOVER**: if the data claim fails the anchor audit, re-identify from the independent
  anchor source and audit again.
- 12 worlds × 2 salts × 2 panels × 4 modes = **192 episodes**, 0 model calls.

## Result

**Preregistered verdict: `SOURCE_INDEPENDENCE_SUPPORTED_WORLD_OUT_OF_SCOPE`.**

| data panel | NONE | SOURCE_5 | WORLD_5 | ANCHOR_SOURCE_5 |
|---|---|---|---|---|
| p3_m2_ad | 23/24 | 0 → 21/24 | 0/24 | 0/24 |
| p5_m3_ad | 23/24 | 0 → 20/24 | 0/24 | 0/24 |

- An independent source repairs a source-specific fault: under SOURCE_5 the data claim is 0/24 and
  failover is 21/24 and 20/24, with **0 false accepts**.
- A **world** fault is out of scope: both sources see it, failover 0/24 and 0/24.
- A corrupted anchor cannot fail over: 0/24 and 0/24. The switch is the cause (H5).
- Replication: NONE 12/24 and 11/24; SOURCE_5 12/24 and 11/24; WORLD_5 0/24 and 0/24.

## Evidence

- Bundle: https://clawx.click/evidence/e372a-source-independence-2026-11-26/
- Page: https://cainstudio.online/e372a.html
- **OMEGA-000000408 ALLOWED** · Merkle `14f613b4…` · verifier **24/24** · tamper **19/19**.
- Tests `tests/test_e372a.py` (8 pass).

## Limits

Constructed exact-DNF worlds; designed data coalition, not a model; one hash-selected 5% mask; the
failover anchor is a 3-oracle source whose own independence is assumed, not proven; uniform 80-row
audit; rows are a design cost, not money or latency; one host; engine source withheld; external
reviewer **NOT OBTAINED**. A world-level fault is not repairable by source failover; it is
unidentifiable from labels alone (concurrent E372). Independence is a property of the **source**, not
the voter.
