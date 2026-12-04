# E95 — harness optimization

## Development (selection set)

| Candidate | Composition | Familiar | Evaluations | Seconds |
|---|---:|---:|---:|---:|
| E95-H0-atom | 0/90 | 60/60 | 90 | 0.21 |
| E95-H1-compose | 60/90 | 56/60 | 46530 | 69.83 |
| E95-H2-nested | 60/90 | 56/60 | 73242 | 107.53 |
| E95-H3-guarded | 60/90 | 56/60 | 46530 | 72.57 |
| E95-H4-adaptive | 60/90 | 60/60 | 27954 | 43.81 |

## Frozen held-out

| Candidate | Composition | Familiar | Novel fusion |
|---|---:|---:|---:|
| E95-H0-atom | 0/90 | 60/60 | 60/60 |
| E95-H1-compose | 79/90 | 56/60 | 56/60 |
| E95-H2-nested | 79/90 | 56/60 | 56/60 |
| E95-H3-guarded | 79/90 | 56/60 | 56/60 |
| E95-H4-adaptive | 79/90 | 60/60 | 60/60 |

## Finding

The conditional composition operator is the improvement: it moves held-out composition from
**0/90** to **79/90** for the selected adaptive
harness, while familiar accuracy stays **60/60** (baseline
60/60). Depth-2 did not help and cost more. The improvement is a harness
change, not a weight update.
