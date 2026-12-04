# Formal verification

Code: `cain/assurance/e56/formal.py`. Results: `artifacts/evolution-56/report.json` → `formal`.

## Z3 models (each = UNSAT of the negated property)

| Model | Invariant | Assumption that carries the weight |
|---|---|---|
| authorization-at-boundary | no execution without valid authority at the boundary | the conjunct list mirrors `runtime.execute` + `verify_capability`; this one is close to definitional, its value is the correspondence and mutation tests below |
| delegation-attenuation | authority cannot increase through delegation (8 hops, scope bitsets + amounts) | child = parent ∧ requested |
| revocation-monotonic | revoked authority cannot be reused; the epoch never decreases | stored as `MAX(old,new)` (the SQL in `hosted_capability.revoke_principal`) |
| cross-org-no-automatic-authority | trust never substitutes for the target's local policy | target evaluates its own `LocalPolicy` |
| quorum (general + f=1..3 finite) | two quorums intersect; no conflicting commit with ≤ f Byzantine; no commit below quorum | honest validators vote once per height |
| key-rotation-window | rotated-out or revoked keys cannot sign new valid evidence | signing time is attested |
| evidence-chain-integrity | changing any entry changes the head | SHA-256 modelled as an injective function |
| failed-verification-never-success | FAIL/ERROR/UNKNOWN never become PASS | composition = conjunction |
| emergency-stop | no execution while stopped; resume needs two approvals | |

**Negative controls**: four planted bugs (union delegation, plain-assignment revocation, trust-only cross-org, rollback that restores revocations) must produce a counterexample. They do; a model that could not find them would be worthless.

## Explicit-state model checker
BFS over grants × revocations × stop flag × epoch × release, actions: execute via adapter A or B (retries), delegate, revoke, emergency stop, deploy, rollback. Invariants: exec only with valid authority, decision independent of adapter, no authority increase, revocations never undone, epoch monotonic, rollback changes no authority, stop not lifted without recovery.

## TLC on the existing TLA+ specs
E56 does not write new TLA+. It runs TLC on every spec under `docs/formal-verification/` and `docs/formal/` that has a `.cfg`, with a time bound. A spec that does not exhaust its state space is `INCONCLUSIVE_TIMEOUT`, not PASS.

## Implementation correspondence
`correspondence()` runs randomized traces through the **real** `hosted_capability`, `controlplane.ControlPlane` and `federation.core.Node` and compares every decision with the model. The kernel mutation campaign shows this has teeth: six mutants of `federation/core.py` and `controlplane/store.py` must each produce mismatches.

## Limits
A proved model does not prove the code. The model checker's universe is small (2 agents, 2 capabilities, 3 releases). TLC models are abstract and pre-date E56.
