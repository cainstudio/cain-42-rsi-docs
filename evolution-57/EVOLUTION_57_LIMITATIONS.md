# Evolution 57 — limitations, blockers and final grading

Status: **PRE-PRODUCTION**. Numbers: `EVOLUTION_57_ACCEPTANCE_REPORT.md`, `ADVERSARIAL_TEST_REPORT.md`, `PERFORMANCE_BENCHMARKS.md`, `FORMAL_VERIFICATION_REPORT.md` (all generated from `artifacts/evolution-57/report.json`).

## Limitations
1. **Bypass**: only writes that go through `engine.commit` are governed. A process that can write the store or call the external service directly is not controlled (E58: database adapter as the only write path).
2. **Single node**: one SQLite store; commits serialize on its writer lock. No multi-node causal store; replica propagation is SIMULATED.
3. **Oracle policy in AgentDojo**: capabilities were derived from ground truth. The replay shows the mechanism under a perfect task-scoped policy, not real policy inference; no LLM was run; InjecAgent and ASB were not run (they need model inference).
4. **Integration honesty assumption**: reads, sinks and provenance tags are declared by the integration; an undeclared read is invisible to flow control.
5. **Evidence**: the observer is CAIN-operated and measures only the governed store; a bundle producer can omit a revocation node (not detectable until revocations are anchored in the E52 log); no selective disclosure for bundles.
6. **No comparative run** against external projects (G20 FAIL): the matrix is README/abstract-based.
7. **HF demo not published** (G22 BLOCKED: owner credentials).
8. **Existing-code findings not fixed**: E7 monitor single-use race (20/20 double execution under concurrency), E56 control-plane delegation-revocation gap, E56 schema-version gap.
9. Physical AI is a simulation; no hardware was controlled; CAIN never replaces an emergency stop.
10. Rules (forbidden sequences, aggregation sets, intent) are written by operators; nothing infers intent.
11. Test identities and keys are generated per run; no real person's authority is represented.

## Final grading (A–F)

| Area | Grade | Basis |
|---|---|---|
| Causal authorization architecture | B | signed hash-linked DAG, re-verified chains, task-scoped state — `graph.py`, `engine.py`; single node |
| Trajectory security | B | 18 lab scenarios, 0 unauthorized effects, 0 false denials on controls — `bench.py`; operator-written rules |
| Delegation containment | B+ | 2/4/8/16 hops contained, budget race held, widening/cycle/forgery refused — `test_depth_containment` |
| Information-flow governance | B− | lattice, aggregation, tenant separation tested; depends on declared reads; no declassification flow |
| Commit-time authorization | B+ | 10-point revalidation inside the effect's transaction; thread races 0 violations; external protocol with compensation |
| Execution-boundary enforcement | C+ | boundary is real for the SQLite test store and the harnessed tools; no mandatory-path enforcement for real systems yet |
| Effect-level evidence | B− | stage envelope + separate observer process; CAIN-operated observer; revocation-omission gap |
| Revocation | B | graph-wide, ordered against commits; propagation only simulated |
| Formal verification | B− | 7/7 Z3, 4/4 controls, interleaving model check, implementation correspondence; several models near-definitional |
| Adversarial assurance | B | lab + AgentDojo 949-pair replay (oracle policy); no LLM-driven run |
| Interoperability | C | Node verifier agrees with Python; no AuthZEN/Cedar/OPA/SPIFFE integration; no comparative runs |
| Developer experience | B− | 16-step demo passes from a clean venv with only `cryptography` |
| Open-source completeness | B− | everything local and offline; not yet in an open-core release |
| Performance | B− | ~10 ms p50 end-to-end, ~89 commits/s single thread on SQLite; serializes |
| Production readiness | D+ | pre-production: single node, bypassable without a mandatory path, test keys |
| 2027–2029 roadmap readiness | C+ | concrete measurable milestones; depends on E58 enforcement and external parties |

**Overall: B− (pre-production).**

## Ten most important remaining tasks
1. Make the commit boundary the only write path for a real database (PostgreSQL adapter) — E58.
2. Fix the E7 single-use race (consume the nonce atomically before execute) through the owner approval process.
3. Apply the two E56 KERNEL patches (owner approval).
4. Anchor revocations and bundles in the E52 transparency log (closes revocation omission).
5. AuthZEN-shaped PDP API; optional Cedar/OPA backend.
6. LLM-driven AgentDojo / InjecAgent / ASB runs with recorded model versions, without oracle policies.
7. Join E55 federation trust into the causal graph (cross-org chains).
8. An observer operated by a non-CAIN party.
9. Replace SQLite with a multi-writer store for scale tests; measure under concurrency.
10. Publish the SDK through the open-core pipeline with provenance; HF demo after owner approval.

## Recommended next evolution
Mandatory execution path (E58 as requested): put the commit boundary inside the protected systems (database, Git/deploy, cloud plan) so bypass is structurally prevented rather than documented.
