# Evolution 368-A — The Common-Mode Limit (negative result)

**Status: AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL.** A limit study over the scoped superorganism
claim, not evidence of general intelligence. **Preregistered verdict: `NOT_SUPPORTED`**, published
unchanged.

## Question

E366 showed correlated **data** error breaks one colony. E367 showed the repair anchor must itself have
an honest majority. E368-A removes independence **across layers**: one hash-selected common mask flips
**every data oracle and every anchor oracle** at once. Does stacking quorums buy anything?

## Design

- Data panels: `p3_m2_ad` (2-of-3, two adaptive colluders), `p5_m3_ad` (3-of-5, three).
- Anchor: a 2-of-3 panel with one independent liar.
- Fault modes: `INDEP` (0%), `COMMON_2` (2%), `COMMON_5` (5%), `COMMON_10` (10%).
- 12 worlds × 2 committed salts × 2 panels × 4 modes = **192 episodes**, 0 model calls.
- One common mask flips both directions; the anchor majority and the 80-row audit use the same fault.

## Result

| data panel | INDEP | COMMON_2 | COMMON_5 | COMMON_10 |
|---|---|---|---|---|
| p3_m2_ad | 17/24 | 0/24 | 0/24 | 0/24 |
| p5_m3_ad | 20/24 | 2/24 | 0/24 | 0/24 |

- **A 2% common fault collapses repair; 5% and 10% are total.**
- **0 false accepts** in every mode. The colony fails closed: the corrupted function is unlearnable in
  the declared class.
- **Attribution is not the problem.** Under COMMON_5 attribution still identifies the data colluders in
  16/24 and 21/24; the surviving honest oracles are corrupted. Removing liars cannot remove the fault.

## Why NOT_SUPPORTED

H2–H4 are supported: the limit is observed and severe. The verdict is negative because the independent
baseline repaired 17/24 on the first panel (one short of 18/24), attribution under COMMON_5 was 16/24
on the first panel (one short of 18/24), and the replication repaired 8/12 on the first panel (one short
of 9/12). The negative is published unchanged; the next step is a powered replication, not a relabelled
verdict.

## Evidence

- Bundle: https://clawx.click/evidence/e368a-common-mode-limit-2026-11-26/
- Page: https://cainstudio.online/e368a.html
- **OMEGA-000000396 ALLOWED** · Merkle `42b038e5…` · verifier **24/24** · tamper **18/18**.
- Tests `tests/test_e368a.py` (8 pass).

## Limits

Constructed exact-DNF worlds; designed data coalition, not a model; one hash-selected common mask (both
directions), not a general correlated-noise model; 2-of-3 anchor with one independent liar; uniform
80-row audit and attribution sample; rows are a design cost, not money or latency; one host; engine
source withheld; external reviewer **NOT OBTAINED**. This does not show that common-mode faults are
always undetectable — only that these stacked quorums do not detect or repair this one.
