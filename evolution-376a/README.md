# Evolution 376-A — Source Diversity, Powered

**Status: AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL.** A powered mechanism + negative study;
**preregistered verdict: `NOT_SUPPORTED`**, published unchanged.

## Question

E374-A showed source diversity repairs partial correlation but missed its correlated-majority bound by
one. E376-A repeats the design with fresh salts and **48 worlds per panel**, so the mechanism and the
correlated-majority bound are estimated at power.

## Result

| data panel | A_ONLY | ABC | ABC_SHARED | ABC_DISJOINT |
|---|---|---|---|---|
| p3_m2_ad | 14/48 | 39/48 | 13/48 | 43/48 |
| p5_m3_ad | 19/48 | 42/48 | 12/48 | 45/48 |

- **The mechanism survives power.** A 25%-correlated source repairs 14/19; one correlated + two clean
  sources repair 39/42 (+25/+23), with **0 false accepts**. Disjoint corruption is absorbed (43/45).
- **A correlated majority is degraded, not zero** (13/12). At power the 25%-correlated single source is
  less fatal than the 24-world estimate: the cliff is real but sample-dependent.
- **Why NOT_SUPPORTED:** H2/H4 supported; H1 missed (14/19 vs ≤10), H3 missed on p3 (13 vs ≤12), H5
  missed on p5 (+23 vs +24), H6 missed. The negative is published unchanged.

## Evidence

- Bundle: https://clawx.click/evidence/e376a-source-diversity-powered-2026-11-26/
- Page: https://cainstudio.online/e376a.html
- **OMEGA-000000421 ALLOWED** · Merkle `3468ca3d…` · verifier **24/24** · tamper **19/19**.
- Tests `tests/test_e376a.py` (7 pass).

## Limits

Constructed exact-DNF worlds; designed data coalition, not a model; one hash-selected 5% data fault;
source correlation is 25% of those rows; the sources are modelled by their majority label; uniform
80-row audit; rows are a design cost, not money or latency; one host; engine source withheld; external
reviewer **NOT OBTAINED**. The mechanism is supported; the fixed episode gates were too tight.
