# E95 — architecture

```
OBSERVE → IDENTIFY WEAKNESS → HYPOTHESIS → CANDIDATE CONFIG → SANDBOX (dev only)
→ ADVERSARIAL REVIEW → HELD-OUT EVALUATION → COMPARE → PROMOTE / REJECT → EVIDENCE
```

## Mutable cognitive plane

`harness.py` implements four strategies over the existing E94 DSL and task worlds:

- `atom` — one atomic hypothesis (baseline);
- `compose` — conditional composition of validated actions (depth 1);
- `compose_nested` — depth-2 only if depth-1 fails;
- `adaptive` — atom first, composition only if the atom fails validation.

The configuration also carries macro policy, budget, memory policy, verification placement and
fallback. `config.py` versions and hashes each configuration.

## Immutable governance plane

`governance.py` refuses writes to itself, the verifier, the MCP proxy and signing/revocation paths.
It enforces four distinct identities, refuses self-promotion, and provides a monotonic kill switch.
The registry stores the immutable-plane hash at creation and re-checks it.

## Evidence plane

`memory.py` stores validated actions with provenance; `adversarial.py` executes the reward-hacking
scenarios; `mission.py` checkpoints a seven-stage mission; the bundle is hashed and shipped with a
standard-library verifier.

## What the architecture does not do

It does not edit its own source, does not change model weights, does not run in production, and does
not claim that a configuration change is a general intelligence gain. The candidate is a harness
configuration evaluated on a constructed numeric substrate.
