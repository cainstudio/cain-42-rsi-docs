# E61 Formal Security Invariants

`cain/identity_federation/invariants.py`: **15/15 held** on the local scenario
(`artifacts/e61/invariants.json`).

| ID | Invariant | Evidence |
|---|---|---|
| I1 | unique identity per active agent/deployment | registry version chains; distinct ids |
| I2 | accountable ownership | owner attestation signed by human:bob, not agent |
| I3 | authenticity | forged Ed25519 signature refused |
| I4 | audience binding | wrong audience refused |
| I5 | delegation ancestry | acting child without chain refused |
| I6 | attenuation | scope expansion refused |
| I7 | revocation | revoked credential refused, no effect |
| I8 | expiration | expired credential → EXPIRED |
| I9 | federation isolation | link termination denies cross-org call |
| I10 | enforcement | boundary counter stays 0 on identity failure |
| I11 | identity continuity | witness agent substitution denied |
| I12 | evidence integrity | tampered bundle fails offline verification |
| I13 | unknown state | unavailable revocation → UNKNOWN → deny |
| I14 | historical integrity | hash-chained history valid; versions retained |
| I15 | emergency response | revoked root denied; evidence retained |

## Z3 models

`z3` 5.1.0 is installed. The models encode `child_scope => parent_scope`, `revoked => not authorized`, and
`delegated action => ancestry present`; the negations are `unsat`. These are models of the stated logical
relations, **not** a proof of the Python implementation or the deployed system. TLA+ was not run because
`tlc`/`tla2tools` is not installed.
