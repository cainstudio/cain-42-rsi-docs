# Evolution 373-A — The Source-Correlation Tolerance Curve (negative)

**Status: AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL.** A tolerance/limit study; **preregistered verdict:
`NOT_SUPPORTED`**, published unchanged.

## Question

E372-A showed that an independent source repairs a source-specific fault. How independent must it be?
The failover anchor shares 0/25/50/75/100% of the data source's 5% fault rows.

## Design

- Data panels: `p3_m2_ad` (2-of-3, two adaptive colluders), `p5_m3_ad` (3-of-5, three).
- Data source fault: 5% of rows. Anchor shares a hash-selected 0/25/50/75/100% subset of those rows.
- FAILOVER: if the data claim fails the anchor audit, re-identify from the anchor source.
- 12 worlds × 2 salts × 2 panels × 5 shares = **240 episodes**, 0 model calls.

## Result

| data panel | 0% | 25% | 50% | 75% | 100% |
|---|---|---|---|---|---|
| p3_m2_ad | 21/24 | 2/24 | 3/24 | 0/24 | 0/24 |
| p5_m3_ad | 20/24 | 5/24 | 2/24 | 0/24 | 0/24 |

- **The tolerance is near zero.** A 25% shared fault — only **1.25% of all rows** — collapses repair
  from 21/20 to 2/5. At 50% it is 3/2; at 75% and 100% it is 0/0.
- **0 false accepts** at every level.
- **The curve is a cliff, not a dial.** This is unidentifiability in practice (E372-U): a coherent
  corrupted world is indistinguishable from the truth, so even a small shared channel makes the
  failover claim fail closed.

## Why NOT_SUPPORTED

H1, H2, H4 and H5 are supported. **H3 (monotone)** fails because the p3 curve reverses by one episode
(21 → 2 → 3 → 0 → 0). **H6 (replication endpoints)** fails because the p5 clean endpoint reached 8/12,
one short of 9/12 (p3 reached 11/12). The negative is published unchanged.

## Evidence

- Bundle: https://clawx.click/evidence/e373a-correlation-curve-2026-11-26/
- Page: https://cainstudio.online/e373a.html
- **OMEGA-000000411 ALLOWED** · Merkle `0845ec8c…` · verifier **24/24** · tamper **19/19**.
- Tests `tests/test_e373a.py` (7 pass).

## Limits

Constructed exact-DNF worlds; designed data coalition, not a model; one hash-selected 5% data fault;
the anchor shares a hash-selected k% subset; the failover anchor's residual independence is assumed,
not proven; uniform 80-row audit; rows are a design cost, not money or latency; one host; engine source
withheld; external reviewer **NOT OBTAINED**. The result does not show that any shared fault is always
fatal in every representation — only that in this class the tolerance is a cliff.
