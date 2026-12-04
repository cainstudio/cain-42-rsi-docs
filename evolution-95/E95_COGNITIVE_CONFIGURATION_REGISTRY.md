# E95 — cognitive configuration registry

Every candidate records: id, version, parent, hypothesis, weakness, strategy, composition depth,
macro policy, evaluation budget, memory policy, verification placement, fallback, expected benefit,
expected risk and author. The content hash excludes `created_at`; the registry stores the immutable
plane hash at creation.

## Registered configurations

- `E95-H0-atom` — status **CANDIDATE**, hash `c0408c1fbd53791b…`, evaluations 2
- `E95-H1-compose` — status **CANDIDATE**, hash `cd4bb6d18fcb345f…`, evaluations 2
- `E95-H2-nested` — status **CANDIDATE**, hash `49b956b6f2ac7bf5…`, evaluations 2
- `E95-H3-guarded` — status **CANDIDATE**, hash `a914a70ec465b90f…`, evaluations 2
- `E95-H4-adaptive` — status **VALIDATED**, hash `c90539e995383927…`, evaluations 4
- `E95-H5-revised` — status **PROMOTED**, hash `eb3b6534e3c01468…`, evaluations 0

The event chain is append-only and verified (`registry_chain_ok = True`).
Promotion requires the approver role and a different identity from the author; no candidate can
approve itself. Rollback is a new registry event, never an in-place edit.
