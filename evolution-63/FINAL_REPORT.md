# Evolution 63 — Final Report

## 1. Repository

| Item | Value |
|---|---|
| Branch | `evolution-47-48-49` (existing working branch; no new branch created to avoid disturbing uncommitted session state) |
| Starting commit | `ea8a25603756ba9a88a2953fbdcc76ffe07cac76` — `Evolution 62: MCP enforcement boundary …` |
| Final commit | HEAD after this commit; `git log -1 --format='%H %s'` |
| Pre-existing work | 675 modified/untracked files from earlier sessions were committed first, not discarded |

## 2. Files

**Created (implementation):**
`cain/aos/{__init__,model,journal,kernel,budget,capabilities,memory,composition,governance,runtime,supervisor,recovery,swarm,skills,verify,missions,lab,invariants,check,benchmark,cli}.py`;
`scripts/evolution63/verify_e63_offline.py`;
`tests/test_e63_aos.py`.

**Created (evidence):** `artifacts/e63/{lab,benchmark,invariants,capabilities,reference_missions}.json`,
`artifacts/e63/missions/*` (three mission bundles with workspaces and verifiers).

**Created (docs):** this directory, 30 files.

**Modified:** `AGENTS.md` (permanent-memory entry). No existing module was rewritten.

## 3. What was integrated

- Mission contract and explicit state machine (20 states, literal edges).
- Durable hash-chained journal with SQLite append-only triggers and checkpoints.
- Capability registry over the 75 SKU catalog with filesystem/import verification.
- Composition engine with dependency graph, cycle detection, risk and eligibility checks.
- Deterministic mission authority (typed decisions, operation binding, no LLM).
- Governed runtime executing real Agentic 75 engines through adapters.
- Effect observer: artifact SHA-256 before/after each step.
- Memory fabric: 9 classes, tenant isolation, provenance, quarantine, tombstones, chain.
- Budget governor with external-authorizer rule.
- Delegation runtime with authority attenuation and evidence-gated result acceptance.
- Recovery engine with hard no-retry rules.
- Progress supervisor.
- Verified skill registry.
- Offline evidence bundle and import-free verifier.
- Three reference missions, 34-attack lab, 22 invariants, 4-variant benchmark.

## 4. Measured results

| Metric | Value |
|---|---|
| E63 tests | **27 passed** |
| Combined regression (E63 + E62 + E61 + causal) | **134 passed** |
| SKUs catalogued / importable / adapter-executable | 75 / 75 / **74** |
| Distinct SKUs executed in three reference missions | 11 |
| Reference missions COMPLETED | **3/3** |
| Mission bundles offline-verified | **3/3** |
| Adversarial attacks blocked | **34/34**, 0 bypassed |
| Invariants held | **22/22**; Z3 unsat for I3, I5, I10 |
| Benchmark verified completion (AOS vs A/B/C) | **4/4 vs 0/4 / 0/4 / 0/4** |
| Benchmark false success | AOS **0**, baseline C **1** |
| Benchmark crash recovery | AOS **4/4** |

## 5. Failed and skipped tests

- E63: 0 failed, 0 skipped.
- E62: 47 passed (run at start and after E63 changes).
- E61: 35 passed.
- Causal/E60-related: 25 passed.
- Not run in full: the entire repository suite (thousands of modules). Only the suites related to E60/E61/E62/E63
  were executed. That is a real gap in the regression claim.

## 6. Acceptance gates

32 PASS, 7 PARTIAL, 0 FAIL, 0 BLOCKED. The seven partial gates are G16 (planner), G20 (parallel execution),
G22 (budget enforcement breadth), G23 (skill verification is caller-supplied), G28 (verification is local, not
third-party), plus the caveats attached to G03 (one SKU has no adapter) and G30 (n=4). See `ACCEPTANCE_GATES.md`.

## 7. Performance

No production benchmark. The synthetic harness runs 250 steps in ~0.07 s of runtime bookkeeping on this host;
that is not a service latency figure and is not reported as one. SQLite is single-writer. Offline verification of
a mission bundle is a sub-second local operation at these sizes. No p50/p95/p99 service numbers exist because
there is no service.

## 8. Security weaknesses discovered

1. A crash between an engine's side effect and the `EXECUTED` journal write can duplicate the effect on resume;
   the journal and the engine are not in one transaction.
2. Memory has a DELETE trigger but no UPDATE trigger; substitution is detected by the chain, not prevented.
3. The standalone verifier trusts `manifest.json`; an attacker who rewrites the manifest alongside the journal
   passes local verification. An external anchor is required.
4. `MissionAuthority` consumes budget while deciding, so repeated decision calls can drain budget without execution.
5. The swarm governs delegation but not each child operation.
6. No sandbox: a malicious engine runs with the runtime's privileges.
7. `i22` is a string scan, not a safety proof.

## 9. Deployment limitations

Nothing was deployed. No site, DNS, payment, customer or paid infrastructure was touched. AOS has no network
surface and no production configuration. A deployment would need: the E62 gate wired, identity registry populated,
a sandbox, encrypted storage, authenticated operators, monitoring and an external anchor.

## 10. Public claims requiring correction

See `PUBLIC_TRUTH_AUDIT.md`. The most important: do not say "all 75 integrated", "production-ready",
"multi-model", "sandboxed", "proactive runtime", "independently audited", or "the agent learns".

## 11. Grades

| # | Area | Grade | Basis |
|---|---|---|---|
| 1 | Mission control | **A−** | explicit machine, completion gate, cancel, approvals; no distributed control |
| 2 | Mission state integrity | **A−** | literal edges, journal, checkpoints; tamper evidence not immutability |
| 3 | Capability registry | **A−** | 75 manifests, import/filesystem verification, 74 executable |
| 4 | Agentic 75 integration | **B+** | 74 adapter-executable, 11 exercised in missions, sample records only |
| 5 | Capability composition | **B+** | graphs, cycles, risk, eligibility; no automatic planning |
| 6 | Extended-horizon execution | **B+** | 250 steps, crash recovery; no concurrency, no multi-host |
| 7 | Persistent memory | **B+** | 9 classes, provenance, quarantine, chain; lexical only, no encryption |
| 8 | Memory integrity | **B+** | chain + triggers; UPDATE not trigger-blocked |
| 9 | Memory reconstruction | **C+** | checkpoints + source preservation; no token-budget compaction |
| 10 | Mission continuity | **A−** | digest checkpoints, resume, duplicate-step skip |
| 11 | Multi-agent coordination | **B** | delegation governance; no process spawning, no collusion model |
| 12 | Delegation security | **A−** | attenuation for capabilities/resources/depth; per-op gap |
| 13 | Adaptive recovery | **B+** | hard no-retry rules; no compensation |
| 14 | Verified skill formation | **C+** | publish gate; caller-supplied verification; not executable |
| 15 | Resource governance | **B−** | tool_calls + wall time enforced; other dimensions recorded only |
| 16 | Whole-lifecycle authorization | **B+** | 20 points mapped, 2 partial; E62 gate optional |
| 17 | Runtime enforcement | **B+** | non-ALLOW never executes; in-process only |
| 18 | Model orchestration | **F (not implemented)** | interface + review engine only |
| 19 | Sandboxed execution | **F (not implemented)** | no OS isolation |
| 20 | Evidence integrity | **B+** | chain + artifacts + offline verifier; no external anchor |
| 21 | Adversarial resistance | **B** | 34/34 local attacks; not an audit |
| 22 | Formal verification | **B−** | 22 runtime checks + 3 Z3 lemmas; no TLA+/Alloy |
| 23 | Benchmark performance | **C+** | synthetic, n=4, control behaviour only |
| 24 | Developer usability | **B+** | CLI, quickstart, 27 tests, no new deps |
| 25 | Open interoperability | **C** | clean Python contracts; no ecosystem integration |
| 26 | Deployment readiness | **D** | not deployed, no auth surface, no sandbox, plaintext |
| 27 | Public claim accuracy | **A−** | explicit audit and do-not-say list; nothing published |

**Overall engineering grade: B.** Strong local enforcement and evidence discipline; the production, model,
sandbox and interoperability layers are not built. A B− starting point did not become an A because modules and
documents were added.

## 12. Reproduction

```bash
git log -1 --format='%H %s'
python3 -m pytest tests/test_e63_aos.py -q                     # 27 passed
python3 -m pytest tests/test_e62_boundary.py tests/test_e62_bypass_lab.py -q   # 47 passed
python3 -m pytest tests/test_e61_commit_binding.py tests/test_e61_failure_model.py \
  tests/test_e61_federation_delegation.py tests/test_e61_identity_model.py \
  tests/test_e61_lab_verifier.py tests/test_e61_workload.py -q  # 35 passed
python3 -m cain.aos.cli catalog --json
python3 -m cain.aos.cli lab
python3 -m cain.aos.cli invariants
python3 -m cain.aos.cli missions --out /tmp/e63
python3 -m cain.aos.cli bench --lengths 10,50,100,250
python3 -m cain.aos.cli verify /tmp/e63/software_engineering/evidence
```

## 13. Evolution 64 recommendation

Build the missing production edges in this order:

1. **Transaction boundary**: make the engine call and the `EXECUTED` journal write recoverable (intent record,
   idempotency key, reconciliation), closing weakness 1.
2. **Sandbox**: run engines in a container with no network, read-only root and a workspace mount; prove escape
   resistance with tests. Without this, do not call AOS an agent runtime.
3. **E62 gate by default**: require the identity gate and permit guard for every consequential step, with a
   populated registry and pinned issuers, and prove a denied call from a non-CAIN client produces no effect.
4. **Proposal layer**: a model may propose a plan; the deterministic engine validates and authorizes it. Record
   model provenance. This is where "multi-model" can become real without letting a model decide its authority.
5. **External anchor**: co-sign the journal head with the existing validator cluster and store the receipt
   outside the host, so truncation/rewrite is detectable.
6. **Concurrency and multi-process**: a writer lease + fencing token for the journal; then measure real p50/p95/p99.
7. **Interoperability**: MCP and A2A adapters, plus an HTTP API with authentication, before claiming ecosystem support.

Do not add more SKUs or more documents before 1–3 exist.
