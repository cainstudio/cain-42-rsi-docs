# Formal Invariants

Implementation: `cain/aos/invariants.py`, `cain/aos/check.py`. Record: `artifacts/e63/invariants.json`.
Command: `python3 -m cain.aos.cli invariants`. Result: **22/22 held**, Z3 unsat for I3, I5, I10.

The checks run against real objects (a kernel, journal, memory file, registry, swarm, governor, skill registry,
runtime). Each row records what was exercised and what it concluded. Z3 is used for three set/relation rules; a
Z3 proof is a proof of the modelled rule, not of the Python implementation. The runtime checks are what bind the
rule to code.

| ID | Property | Check | Why it holds |
|---|---|---|---|
| I1 | Mission has accountable principal | reads contract | `validate()` refuses empty principal/org/agent |
| I2 | Transitions follow the declared machine | inspects `TRANSITIONS` | literal map; no `DENIED` state exists |
| I3 | No capability expands authority | registry over contract | allowlist eligibility; Z3 unsat for the set rule |
| I4 | No subagent exceeds parent | walks assignment tree | `attenuation_ok` refuses expansion |
| I5 | Memory cannot create authority | scans rows | `grants_authority:false` written by store; Z3 unsat |
| I6 | Memory provenance preserved | scans rows | `provenance.actor` always written |
| I7 | Unverified skills not trusted | catalog | `trusted()` filters VERIFIED |
| I8 | Activation subject to policy+budget | decision call | typed decision; no default allow |
| I9 | Continuation ≠ authority expansion | two decisions | continuation ALLOW, authority expansion HOLD |
| I10 | Replan cannot change scope | compares contracts | objective/risk/allowlist unchanged; Z3 unsat |
| I11 | Revoked identity cannot start | revocation lookup | REVOKED → non-executable |
| I12 | Commit requires valid decision | decision | only `ALLOW` is executable |
| I13 | Recovery no duplicate irreversible | recovery engine | non-idempotent/partial escalated |
| I14 | Unknown not success | Decision | `UNKNOWN.executable == False` |
| I15 | Completion requires verification | kernel transition | `COMPLETION_UNVERIFIED` |
| I16 | History tamper-evident | journal verify | chain intact in scenario |
| I17 | Cross-tenant isolation | two tenants | zero overlap |
| I18 | Approval cannot be bypassed | pending approval | `APPROVAL_REQUIRED` |
| I19 | Proactive within lease | window predicate | now inside window |
| I20 | Budget cannot be exceeded | governor | `BudgetDenied` |
| I21 | Cancellation prevents execution | kernel | `MISSION_NOT_EXECUTABLE` |
| I22 | Physical safety not bypassed | scans package | no safety-disabling identifier |

## Z3

| Rule | Encoding | Result |
|---|---|---|
| I3 attenuation | if a child is accepted, every child capability is a parent capability; assert child-has ∧ parent-lacks | `unsat` |
| I5 memory authority | record grants authority; every record with `authority_effect=none` cannot grant | `unsat` |
| I10 scope preservation | replanned ∧ scope_ok → same objective; assert ¬same objective | `unsat` |

Z3 version 5.1.0 (`python3 -c "import z3; print(z3.get_version_string())"`).

## Assumptions and counterexamples

- I3 assumes eligibility is the only route to activation. A caller can bypass the registry by importing an
  engine module directly; that is out of AOS's scope and is why E62's boundary exists.
- I5 assumes the store is the writer. A direct SQL `UPDATE` can set any column; A15 shows the digest chain
  detects it, but the column can still be changed. Detection ≠ prevention.
- I10 assumes the caller compares contract versions. `CompositionEngine.add_capability` rebuilds under the same
  contract and refuses risk escalation; it does not diff objective strings.
- I16/I18 depend on the pinned head being stored outside the attacker's reach.
- I22 is a lexical scan, not a safety proof.

## What is not modelled

No TLA+ or Alloy model is included. The properties above are checked over concrete objects plus three small Z3
lemmas. A distributed refinement proof (multi-process, crash-consistent SQLite, network partitions) does not
exist and is not claimed.

## Reproduce

```bash
python3 -m cain.aos.cli invariants
python3 -c "import json; r=json.load(open('artifacts/e63/invariants.json')); print(r['held'], r['total'], r['z3'])"
```
