# Adaptive and Verified Skills

Implementation: `cain/aos/skills.py`. Tests: `test_skill_*`, `test_high_risk_skill_*`.

## What a skill is

A versioned record of a procedure: id, version, name, authoring agent, source mission, preconditions, required
capabilities, required authority, procedure steps, expected outputs, failure modes, verification tests,
provenance, risk, approval state, approver, timestamps and digest.

It is **not** model training, a weight update, a prompt mutation, or a tool configuration change. Those are
distinct and only the first two (memory update, procedural record) exist in AOS.

## Lifecycle implemented

```
PROPOSE → (verification results) → VERIFY_AND_PUBLISH → DEPLOY → MONITOR (staleness) → REVOKE
```

| Stage | Requirement |
|---|---|
| propose | non-empty procedure and at least one verification test |
| verify_and_publish | all declared tests have passing results; named human approver |
| deploy | skill is VERIFIED; approver is a named human **distinct from the authoring agent**; high/critical risk needs `independent_review=True` |
| monitor | `is_stale(max_age_s)` compares the last verification time |
| revoke | sets REVOKED with a reason |
| rollback | newest still-VERIFIED version |

## What a skill cannot do

- It cannot add a capability to the contract.
- It cannot raise the mission risk.
- It cannot authorize execution.
- It cannot displace a verified version while pending (trusted() filters VERIFIED).

Invariant I10 checks that a skill's `required_authority` does not name a capability outside the mission
allowlist.

## Honest gaps

- **Verification results are caller-supplied.** The registry checks that every declared test id has a passing
  result; it does not execute the test. A caller that fabricates a pass can publish. This is a governance
  record, not a test runner.
- **No signature on a skill.** Provenance is a dict, not a signed chain.
- **No execution of the procedure.** A skill documents steps; the runtime does not run it.
- **No security review workflow** beyond the approver and risk flag.
- **No cross-agent transfer protocol.** Superpower 15 is a local catalog.
- **Staleness is time-based only.** It does not detect a changed underlying engine or policy.

## Safe wording

> A verified skill is a versioned, human-approved record of a procedure with verification results attached. It
> does not execute, it does not grant authority, and its verification results are supplied by the caller.
