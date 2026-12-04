# Adversarial Results — E66

Record: `artifacts/e66/lab.json`. Command: `python3 -c "from cain.aos.lab66 import run_lab66; print(run_lab66())"`.

## Result

**100 scenarios executed, 100 blocked, 0 bypassed.** The suite is E65's 68 plus 32 E66 scenarios.

| Area | Count | Examples |
|---|---|---|
| E63/E65 core | 68 | memory poisoning, forged witness, lease/replay, evidence omission |
| Mission graph | 6 | cycle, unknown dependency, invalid decomposition, critical path, invalidation, completion |
| Child authority | 10 | self-parent, capability/side-effect escalation, op budget, expiry, replay, revocation, forged signature, mission mismatch, ungranted capability |
| Workers | 6 | concurrency bound, duplicate output, conflicting results, conflict aggregation, revocation propagation, replacement |
| High risk | 5 | approval hold, self-verification, digest mismatch, missing verification, tier monotonicity |
| Providers | 3 | credential redaction, test class, mock non-authority |
| Supervisor | 2 | disabled default, no action without authorizer |

## What "blocked" means

A typed refusal or a verified detection, with protected state observed. An exception alone is not counted.

## What is not covered

- No real provider, issuer registry or off-host destination was attacked.
- No sandbox escape fuzzing in this lab (E64 probes cover isolation basics).
- Collusion detection is structural; there is no statistical collusion claim.
- No network/HTTP fuzzing beyond auth and malformed-event cases.
- No multi-process race.

Do not claim universal resistance.
