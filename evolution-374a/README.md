# Evolution 374-A — Source Diversity Repairs Partial Correlation

**Status: AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL.** A mechanism + negative study; **preregistered
verdict: `NOT_SUPPORTED`**, published unchanged.

## Question

E373-A found a cliff: one failover source sharing 25% of the data fault is already fatal. Can a
**majority of sources** outvote the correlated one?

## Design

- Data panels: `p3_m2_ad` (2-of-3, two adaptive colluders), `p5_m3_ad` (3-of-5, three).
- Data source fault: 5%. Sources: `A_ONLY` (one 25%-correlated), `ABC` (one correlated + two clean),
  `ABC_SHARED` (all three share the same 25%), `ABC_DISJOINT` (each corrupt on a disjoint quarter).
- FAILOVER sees the 3-source majority label.
- 12 worlds × 2 salts × 2 panels × 4 modes = **192 episodes**, 0 model calls.

## Result

| data panel | A_ONLY | ABC | ABC_SHARED | ABC_DISJOINT |
|---|---|---|---|---|
| p3_m2_ad | 2/24 | 21/24 | 4/24 | 19/24 |
| p5_m3_ad | 4/24 | 20/24 | 5/24 | 22/24 |

- **Source diversity buys the repair:** one correlated source 2/4 → one correlated + two clean 21/20
  (+19/+16), with **0 false accepts**.
- **Disjoint corruption is absorbed:** 19/22, because no row has two corrupt sources.
- **A correlated majority is still fatal:** 4/5. Diversity, not the number of voters, is the property
  that matters.
- **Why NOT_SUPPORTED:** H1/H2/H4/H5 supported; **H3** missed by one on p5 (5/24 vs ≤4), and **H6**
  replication p5 ABC_SHARED reached 4/12 (gate ≤2). The negative is published unchanged.

## Evidence

- Bundle: https://clawx.click/evidence/e374a-source-diversity-2026-11-26/
- Page: https://cainstudio.online/e374a.html
- **OMEGA-000000415 ALLOWED** · Merkle `50efdeeb…` · verifier **24/24** · tamper **19/19**.
- Tests `tests/test_e374a.py` (7 pass).

## Limits

Constructed exact-DNF worlds; designed data coalition, not a model; one hash-selected 5% data fault;
source correlation is 25% of those rows; the three sources are modelled by their majority label, so
per-source independence is assumed; uniform 80-row audit; rows are a design cost, not money or latency;
one host; engine source withheld; external reviewer **NOT OBTAINED**. The mechanism is real; the strict
correlated-majority bound was missed by one episode.
