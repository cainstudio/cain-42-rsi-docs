# OEL-1 — Open-Ended Lineage

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL** · external review NOT OBTAINED · 0 model calls.

## Question

META-1, IOP-2, ORG-1, COE-1 and GENESIS-2 plateau after one or two productive meta-steps. XGR-1
showed the alphabet was a limit; LEX-2 showed real diversity pays; COE-1 showed coevolution breaks
the plateau once. OEL-1 joins all three and asks:

> Can a lineage complete a capability it **cannot invent alone**, and does verified cross-lineage
> exchange raise the joint ceiling beyond every single mechanism on both salts?

## Design

- Two lineages, **partitioned alphabets**:
  - A `{MAC_A, PAR4, TT4}` can express `PX_A = parity4 XOR DNF2(4)`.
  - B `{MAC_B, PAR3, TT5}` can express `PX_B = parity3 XOR majority5`.
  - Neither alphabet can express the other family.
- A **generated research macro** (`MAC_A`, `MAC_B`) is a composed capability: parity stage + table
  on the residual. The instance is derived from the committed salt.
- Arms: `FROZEN`, `PROC` (composition only), `GEN` (own grammar only), `COEVO` (composition +
  own grammar), `OEL` (all three + verified exchange).
- A move is admitted only if the chosen plan buys ≥ 0.05 on meta-dev **and** its first step buys
  ≥ 0.05 on a separate verify split. Exchange is admitted only after the receiver re-checks the
  foreign macro on its own split.
- Endpoint: the **foreign hard family** — the one the lineage cannot invent alone — on a fresh eval
  salt per generation, never used by any decision.
- RSD-1 gate: SESOI 0.10, paired unit = one sealed world of the foreign family, n = 24 per
  contrast, MDE80 and required n reported, four-outcome rule
  (`CONFIRMED / INFORMATIVE_NULL / UNDERPOWERED / NEGATIVE`).

## Result

Filled from `artifacts/oel/OEL_RUN_REPORT.json` by `scripts/evolution_oel/build_oel.py`.

## Limits

- Constructed boolean families; the generator family and the alphabet partition are
  **operator-declared**. The organism selects, verifies and exchanges; it does not invent the
  composition ex nihilo.
- The macro candidates are declared compositions; the study measures acquisition and exchange,
  not open-ended code synthesis.
- Two salts, two lineages, one host; not an independent external replication.
- The compute control is a matched-language extra-compute control, not matched energy.
- The offline verifier is record-level (engine source withheld). A reviewer with the engine and the
  revealed salts can re-execute.
- No external reviewer, no third-party audit; the study key is integrity, not identity.

## Next cycle (OEL-2), only if earned

1. A **third lineage** and a **fresh, unseen third salt** (replication of the exchange effect).
2. A **macro invented, not declared**: search over the composition of acquired primitives and admit
   the macro only if it beats the declared one on a held-out split.
3. A **real third-party reviewer** running the standalone verifier on the sealed bundle.
4. A **real operational activation** of the exchanged macro through MCPGate with a single-use JIT.

The failure mode to avoid is breadth before replication: do not add arms until OEL-1 replicates on
the fresh salt.
