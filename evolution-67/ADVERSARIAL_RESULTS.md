# Adversarial Results — E67

Record: `artifacts/e67/lab.json`.

**151 executed, 151 blocked, 0 bypassed.** E66's 100 plus 51 E67 scenarios (13 fleet, 30 parameterized
child-authorization denial cases, 8 provider/ClawX/evidence).

| Area | Examples |
|---|---|
| Fleet | ungranted capability, ungranted side effect, replay at worker, bound, revocation, grant file perms, killed worker, replacement, bwrap host read, bwrap network, distinct pid |
| Child matrix | 10 capabilities × 3 side-effect classes; only the granted pair allowed |
| Provider | record class/request id, no credential material |
| ClawX | fleet/risk event accepted, unknown event type rejected |
| Evidence | v4 schema/verifier presence, three reference missions |

## Limits

- The 30 child-matrix rows are parameterized denial cases, not 30 distinct vulnerabilities.
- In-process/local only; no real provider, issuer or off-host destination was attacked.
- No fuzzing of the JSON-line protocol.
- No multi-parent fleet exhaustion test.
- Collusion detection is structural.

Do not claim universal protection.
