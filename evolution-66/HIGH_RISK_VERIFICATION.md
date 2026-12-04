# High-Risk Verification

Implementation: `cain/aos/highrisk.py`. Tests: `test_risk_*`.

## Tiers

| Tier | Class | Independent verification | Human approval |
|---|---|---|---|
| 0 | read-only research | no | no |
| 1 | local artifact | no | no |
| 2 | code/config modification | **yes** | no |
| 3 | identity/access change | yes | no |
| 4 | financial/infrastructure | yes | **yes** |
| 5 | physical actuation | yes | yes |

`classify()` is keyword/side-effect based. It is a policy aid, not a semantic classifier.

## Independent verification

`IndependentVerifier.verify` refuses:

- an empty/`agent`/`self`/`system` verifier;
- the verifier being the actor (self-verification);
- a digest mismatch;
- a scope mismatch.

It records expected/actual digest, expected/actual scope, tier, pass/fail and a digest. `completion_allowed`
requires a passing record for every tier ≥ 2 task.

## Completion

A mission cannot claim completion of high-risk work without these records. The v3 evidence verifier checks
that no record is self-verified and that tier ≥ 2 records passed.

## Physical systems

CAIN never bypasses interlocks, emergency stops, braking or flight termination. Tier 5 requires both independent
verification and human approval, and domain safety controllers remain authoritative. No hardware was tested.

## Limits

- The verifier is a separate identity string, not a separate process or organisation.
- Scope validation is string equality.
- No cryptographic signature on the verification record beyond the bundle digest/chain.
