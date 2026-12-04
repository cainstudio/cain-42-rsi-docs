# CPA — acceptance and limitation report

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Study:** capability acquisition and composition (frontier gate G5).
**Verdict:** `CAPABILITY_ACQUISITION_AND_COMPOSITION_SUPPORTED`.
**Seal:** `OMEGA-000000877` ALLOWED · Merkle `083511d6763beee7335db31880c1e98f…` · sealed `2026-11-29T02:23:47Z`.
**Auditor:** `verify_capa_offline.py` — 204/204 checks from a clean copy.
**Tamper:** 9/9 mutations rejected.
**Public:** 20/20 cross-surface checks.
**External reviewer:** NOT OBTAINED.

## Result in one table

| salt | BASE | BRANCH | POL | COMPOSED | rejected rule | oracle | unseen BASE | unseen BRANCH |
|---|---|---|---|---|---|---|---|---|
| salt 1 | 11 | **24** | 13 | 24 | 13 | 24 | 9 | 21 |
| salt 2 | 13 | **23** | 13 | 23 | 10 | 24 | 10 | 18 |

Data: <https://clawx.click/evidence/capa-capability-acquisition-2026-11-29/>

## Requirement-by-requirement

| requirement | status | evidence |
|---|---|---|
| integrated persistent architecture | PARTIAL | a signed SQLite memory per salt persists the admission, the sealed rows and the retention replay; it is a study store, not the platform's production memory |
| verified acquisition of a new capability | **PASS** | the admitted branching rule solves +13/+10 sealed instances at an identical literal-visit budget; 0 wrong verdicts |
| controlled retention evaluation | **PASS** | a fresh process replays the stored capability after eight new registry records and reproduces the sealed verdicts exactly |
| controlled cross-domain transfer | PARTIAL | near transfer to 4-SAT: 21/18 against 9/10; far/structural transfer **not attempted** |
| capability composition comparisons | PARTIAL | composition (order + polarity) is **safe, not additive**: 24/23 against the best single component 24/23 |
| collective versus equal-resource baselines | NOT TESTED here | covered elsewhere (E419-S, E420-M, E425-L); this study is single-process by design |
| correlated-error and memory-poisoning evaluation | PARTIAL | memory replay refused, tampering detected, memory cannot authorise; poisoning of *content* is covered by E382-M/E432-A, not re-run |
| first-order RSI evaluation | **PASS (bounded)** | the first-order object is the prover's search rule; the gain is sealed and replicated on two salts |
| second-order RSI evaluation | NOT TESTED here | the acquisition *policy* was not varied; MSR/FRJ own G10–G12 |
| evidence of improved research decisions | PARTIAL | the gate refuses a plausible capability at equal work (probing) and refuses a dev-tied polarity offer; the cost of that conservatism is measured, not hidden |
| strong sealed evaluation | **PASS** | two committed salts, 24 sealed instances per family, fresh tags, exact McNemar, tamper suite |
| reproducible artifacts | **PASS** | the bundle ships its generator and prover, so an auditor re-executes rather than trusts |
| correct cryptographic lineage | **PASS** | every memory entry Ed25519-signed and SHA-256 chained; manifest signed; seal ALLOWED |
| consistent public evidence on all four surfaces | **PASS** | 20/20 live checks; same snapshot on every surface |

## Capability registry (states are earned)

| capability | kind | state | measurement |
|---|---|---|---|
| `CPA-salt1-branch` | search_procedure | **VERIFIED** | {"solved": 16, "incumbent_solved": 9, "gain": 7} |
| `CPA-salt1-polarity` | search_procedure | **VERIFIED** | {"solved": 11, "incumbent_solved": 9, "gain": 2} |
| `CPA-salt1-composed` | composition | **COMPOSABLE** | {"composed": 24, "branch": 24, "polarity": 13, "base": 11} |
| `CPA-salt1-transfer` | transfer | **TRANSFER-TESTED** | {"branch": 21, "base": 9, "instances": 24} |
| `CPA-salt1-probing` | search_procedure | **PROPOSED** | {"solved": 8, "incumbent_solved": 9} |
| `CPA-salt2-branch` | search_procedure | **VERIFIED** | {"solved": 16, "incumbent_solved": 7, "gain": 9} |
| `CPA-salt2-polarity` | search_procedure | **PROPOSED** | {"solved": 7, "incumbent_solved": 7, "gain": 0} |
| `CPA-salt2-composed` | composition | **COMPOSABLE** | {"composed": 23, "branch": 23, "polarity": 13, "base": 13} |
| `CPA-salt2-transfer` | transfer | **TRANSFER-TESTED** | {"branch": 18, "base": 10, "instances": 24} |
| `CPA-salt2-probing` | search_procedure | **PROPOSED** | {"solved": 2, "incumbent_solved": 7} |

## What the gate refused, and what that cost

The **failed-literal probing** offer was refused on both salts (`NO_UTILITY_AT_EQUAL_WORK`): it buys fewer
decisions with more inference work and loses at an equal literal-visit budget. The **polarity** offer was
admitted on salt 1 and refused on salt 2. When refused, its arm equals the incumbent, and the refused
offer's sealed result is reported only as an exploratory number — never as an acquired capability.

## Limits (do not quote the result without these)

- Constructed random CNF families; verdicts are objectively checkable but this is not an external SAT benchmark.
- The rule grammar is human-designed; the organism selects and verifies a rule, it does not invent a new inference rule.
- The 'unseen' family (4-SAT) is a near transfer (still random CNF at a different width and density); far/structural transfer is not attempted.
- The incumbent is one fixed weak rule; a stronger incumbent would shrink the measured gap.
- UNSAT is established by exhaustive DPLL completion, not by a third-party DRAT proof object.
- The independent re-execution is a second OS process on the same host, not an independent organisation.
- Two salts x 24 instances; the examiner is a program; 0 model calls; external reviewer NOT OBTAINED; not general RSI.

- The verifier re-executes the campaign with its own copy of the generator and prover; it does **not**
  cross-check every memory payload against the report, so a *re-signed* semantic change to an unused
  memory entry would not be caught (chain edits and report edits are caught).
- `ORACLE` is a post-hoc upper bound chosen on the sealed set itself; it is not a policy and not a claim.

## Reproduce

```
python3 scripts/evolution_capa/freeze_capa.py          # new salts (do not reuse the sealed ones)
python3 -m cain.capability_acquisition.run --salt-name salt1
python3 -m cain.capability_acquisition.run --salt-name salt2
python3 scripts/evolution_capa/finalize_capa.py
python3 scripts/evolution_capa/build_capa.py
python3 clawx-site/evidence/capa-capability-acquisition-2026-11-29/verify_capa_offline.py clawx-site/evidence/capa-capability-acquisition-2026-11-29
python3 scripts/evolution_capa/tamper_capa.py
python3 scripts/evolution_capa/publish_capa.py
python3 scripts/evolution_capa/verify_public_capa.py
```

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL** · generated 2026-11-29T02:31:46Z
