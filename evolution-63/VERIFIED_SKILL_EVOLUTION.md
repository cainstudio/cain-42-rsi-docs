# Verified Skill Evolution

Implementation: `cain/aos/skills.py`. Tests: `test_skill_requires_verification_and_human_approver`,
lab A30/A31. Invariant I7.

## What a skill is

A versioned procedure with: skill id, version, name, authoring agent, source mission, preconditions, required
capabilities, required authority, procedure steps, expected outputs, known failure modes, verification tests,
provenance, approval state, approver, revocation reason and a digest.

A skill is **not** a model update. No weights change. No prompt is trained. The learning cycle in the
specification (OBSERVE → … → PUBLISH) ends at a reusable record, not at a model.

## Lifecycle

```
propose()                 → PENDING   (requires >=1 verification test and a non-empty procedure)
verify_and_publish()      → VERIFIED  (all declared tests passed, named human approver)
revoke()                  → REVOKED
rollback()                → newest still-VERIFIED version
activate()                → refuses anything not VERIFIED
```

`verify_and_publish` refuses:

- an empty result set;
- any failed result;
- a missing result for a declared verification id;
- an approver that is empty, `agent`, `self` or `system`.

## Why a failed skill cannot silently replace a verified one

Publishing is per `(skill_id, version)`. A failed verification leaves the version `PENDING`; `trusted()` returns
the highest **VERIFIED** version, so a newer pending or failed version does not displace it. `activate(skill_id)`
without a version resolves to `trusted()`. Rollback returns the newest verified version after a revoke.

## Measured

- A30: a `PENDING` skill cannot be activated (`UNVERIFIED_SKILL_CANNOT_ACTIVATE`).
- A31: publication with a failed test is refused.
- I7: no pending skill is reported as trusted.

## Limits

- Verification is caller-supplied results. The registry checks that every declared test id has a passing
  result, but it does not execute the test. A caller that fabricates a passing result can publish. This is a
  governance record, not a test runner.
- There is no signature on a skill. Provenance is a dict.
- There is no cross-mission skill marketplace, no transfer protocol, and no privacy review for knowledge
  transfer. Superpower 15 is implemented only as a local catalog.
- Skill procedure execution is not implemented; a skill is documentation of a procedure, not an executable script.
