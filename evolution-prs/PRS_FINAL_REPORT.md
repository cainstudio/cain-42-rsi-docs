# PRS-1 — Pure RSI Genesis (final report)

**Commit basis:** branch `evolution-79`. **Status:** AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL.
**Seal:** OMEGA-000000947 (ALLOWED). **Verifier:** `cain/pure_rsi/verify_prs_offline.py`, 0 failures.
**Tamper:** 8/8 mutations rejected, every semantic mutation re-signed with the bundle key.
**External review:** NOT OBTAINED. **Independent reproductions:** 0. **Model calls:** 0.

## 1. Forensic starting point

The repository's own derived index (`artifacts/state/CAIN42_INTELLIGENCE_STATE.json`) lists
475 sealed studies with these standing bottlenecks: no external reviewer, most evidence
constructed, third-order RSI not established, and capabilities registered but rarely
activated. The most recent comparable studies (IFI-1, META-1, COE-1, IOP-2, ORG-1) report
the same shape: one or two levels of process improvement replicate, then plateau. IFI-1's
level-3 claim was explicitly compute-confounded (its wider meta-improver used ~2.8× the
meta-compute), and no study in the line measures *discovery yield per unit budget*.

PRS-1 attacks exactly that gap: an equal-budget, paired comparison of versioned improvement
procedures, with the meta-step charged for its own pilot.

## 2. What was built

- `cain/pure_rsi/` — DSL and task generator (`dsl.py`), structural abstraction
  (`abstraction.py`), the nine versioned procedure artifacts (`procedures.py`), the arms and
  batch design (`campaign.py`), the JIT-gated signed registry (`memory.py`), the per-generation
  process entry point (`run.py`), and the standalone verifier (`verify_prs_offline.py`).
- `scripts/evolution_prs/` — preregistration + freeze + salt commitment, campaign driver,
  aggregator, bundle builder, tamper suite, publisher, homepage pin.
- `tests/test_prs.py` — six tests over the real engine (determinism, sealed-row separation,
  inheritance solving a re-draw, the frozen baseline having no inheritance move, admission
  refusing a failed capability, single-use permit, verifier accept/reject).

## 3. What actually executed

- 72 OS processes: 2 salts × 6 arms × 5 generations + transfer.
- 2,400 task searches (2 salts × 6 arms × 20 tasks × 5 generations … generation 0 included).
- Every candidate program executed on the 8 visible rows; the 12 sealed rows read only after
  a visible-row match.
- Every admitted capability passed one single-use production JIT permit; the replay of that
  permit was refused in every case.
- Generation 0 was a declared warm-up at 3,000 evaluations so that all arms start generation 1
  from the same library; it is excluded from every hypothesis.

## 4. What improved, and what did not

| hypothesis | result | evidence |
|---|---|---|
| H1 inheritance improves the improver | **PASS** +25 / +24 | I1 49/52 vs I0 24/28 |
| H2 abstraction beats memorisation | **FAIL** | 52/50 vs 49/52 |
| H3 measured ordering | **FAIL** | I3 identical to I2 |
| H4 charged meta-selection | **FAIL** | identical productivity |
| H5 structure beats random generalisation | **FAIL** | RAND 54/51 ahead |
| H6 compounding across generations | **FAIL** | productivity oscillates |
| H7 no transfer | **PASS** | transfer null as predicted |
| H8 retention | **PASS** | 100% of generation-1 capabilities re-execute |
| H9 persistence | **PASS** | chains valid, 0 duplicates, 0 lost |
| H10 governance | **PASS** | single-use permits, replay refused, no authority, tamper detected |

**Verdict `NOT_SUPPORTED`** under the frozen rule. The first level is real and replicated;
the second is null and a cost-matched random control matches it.

## 5. What this means scientifically

The improvement procedure *can* improve once, for a measurable and replicable reason: a
verified capability compresses the search for the next task in its class from a
361-template enumeration to a parameter sweep. That is "intelligence feeds intelligence" at
one level, demonstrated causally (the ablation removes it entirely).

It does **not** compound here. Generalising a capability, ordering candidates by measured
yield, and choosing the order with a charged pilot all produced zero net gain; the random
control is ahead on both salts. The honest reading is that in this substrate the gain is the
*extra candidates*, not their structure — so "abstraction" as implemented is not the
mechanism, and the meta-level is not yet earning its cost.

## 6. Blockers and remaining unknowns

- Long-horizon (24 h+) campaigns: not run.
- External reviewer / independent reimplementation: not obtained.
- Real-world tasks: not used; the substrate is constructed.
- The operator set is declared; the organism does not invent an operator. That is the next
  experiment: a grammar that the organism extends itself, evaluated under the same paired,
  equal-budget protocol.

## 7. Next research objectives, generated from this evidence

1. **Replace the abstraction operator** with one whose value is not reproducible by random
   candidate inflation (e.g. a learned *search-order* prior that is measured, not declared).
2. **Charge the meta-level properly** — the pilot here was too small to help; measure the
   pilot budget where selection starts to pay.
3. **Test a self-extending grammar** under this same protocol, so that "the organism invents
   an operator" stops being an operator-declared assumption.
4. **External replication**: publish the verifier and salts so a third party can re-run the
   campaign without any CAIN code.
