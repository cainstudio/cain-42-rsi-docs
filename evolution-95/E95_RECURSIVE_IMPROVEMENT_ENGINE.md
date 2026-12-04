# E95 — recursive improvement engine

## Executed cycle

1. **Observe:** atom baseline on development composition families.
2. **Weakness:** 0/90 held-out composition (and 0/90 development).
3. **Hypotheses:** conditional composition, depth-2 composition, guarded composition, adaptive composition.
4. **Candidates:** 5 configurations, each hashed and versioned.
5. **Sandbox:** development families only; no held-out access.
6. **Adversarial review:** immutable-plane write, self-promotion, count inflation, split mislabel, poison, kill switch, tamper.
7. **Held-out:** one evaluation per candidate on frozen families.
8. **Compare:** selection rule fixed before the run.
9. **Promote/reject:** E95-H5-revised.
10. **Evidence:** bundle + verifier.

## Why multiple candidates

The engine did not accept the first proposal. Depth-2 was rejected because it added cost without
accuracy. Unguarded composition was rejected because it regressed on familiar tasks. The adaptive
harness was selected because it kept the composition gain and removed the regression.

## What would falsify the claim

A held-out composition score equal to the atom baseline, a familiar regression, or a held-out set
that the candidate had seen. None occurred for the selected configuration; the raw rows are published.
