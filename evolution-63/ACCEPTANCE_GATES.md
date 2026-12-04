# Acceptance Gates (E63)

Every gate reports a status backed by a command and a path. A gate is not PASS because a document says so.

Legend: **PASS** = executed and observed. **PARTIAL** = a real subset works, a named part does not.
**BLOCKED** = cannot be executed in this environment. **FAIL** = executed and did not meet the gate.
**N/A** = does not apply.

| Gate | Status | Evidence | Missing / note |
|---|---|---|---|
| G01 Repository baseline | **PASS** | `docs/evolution-63/FORENSIC_BASELINE.md`; start commit `ea8a256` | — |
| G02 75 catalog entries inventoried | **PASS** | `artifacts/e63/capabilities.json`; `test_registry_inventories_all_75` | — |
| G03 Actual engine status verified per SKU | **PASS** | registry import check + 74-engine probe (`AGENTIC_75_CAPABILITY_REGISTRY.md`) | 1 SKU (`labpreflight`) has no adapter entrypoint |
| G04 Machine-readable manifests | **PASS** | `cain/aos/capabilities.py` `CapabilityManifest.to_dict` | — |
| G05 Capability registry | **PASS** | `CapabilityRegistry`; `test_registry_*` | — |
| G06 Mission contract | **PASS** | `model.py` `MissionContract.validate`; `test_mission_contract_*` | — |
| G07 Mission state machine tested | **PASS** | `test_state_machine_*`, `test_cancel_*`, `test_kernel_completion_*` | — |
| G08 Durable mission journal | **PASS** | `journal.py`; `test_journal_*` | tamper-evident, not immutable |
| G09 Checkpoint and resume | **PASS** | `test_checkpoint_resume_and_tamper_refusal`; benchmark 4/4 recovered | — |
| G10 Persistent memory foundation | **PASS** | `memory.py`; `test_memory_*` | lexical retrieval only |
| G11 Memory provenance and ownership | **PASS** | provenance always written; I6, I17 | — |
| G12 Memory poisoning tests | **PASS** | lab A11–A16 | heuristic patterns, misses paraphrases |
| G13 Composition engine | **PASS** | `composition.py`; `test_composition_*` | — |
| G14 Dynamic capability requests governed | **PASS** | `add_capability`, `authorize_expansion`; A17 | no autonomous proposal layer |
| G15 ≥10 genuinely integrated capabilities | **PASS** | 74/75 executable through adapters; 3 missions execute 11 distinct SKUs | engines run on their own sample records |
| G16 Long-horizon planner | **PARTIAL** | `composition.py` orders a supplied graph; `supervisor.py` | no automatic goal decomposition, no critical-path/alternative plans |
| G17 Progress supervision | **PASS** | `supervisor.py`; A27; `test_supervisor_*` | — |
| G18 Multi-agent delegation | **PASS** | `swarm.py`; A19–A24; I4 | governance record, not a process spawner |
| G19 Authority attenuation | **PASS** | `attenuation_ok`; Z3 I3/I4 | — |
| G20 Parallel task execution demonstrated | **PARTIAL** | plan exposes independent branches in topological order | no concurrent executor; steps run sequentially |
| G21 Adaptive recovery | **PASS** | `recovery.py`; A28/A29; I13 | no compensation/rollback of external systems |
| G22 Resource governor | **PARTIAL** | `budget.py`; enforced for `tool_calls` + wall time | other dimensions recorded, not enforced; emergency reserve not enforced |
| G23 Verified skill formation | **PARTIAL** | `skills.py`; A30/A31; I7 | publish gate exists; verification results are caller-supplied and skills are not executable |
| G24 Cancellation and resumption tested | **PASS** | `test_cancel_*`, `test_checkpoint_*`, benchmark | in-process cancellation only |
| G25 CAIN governance in consequential actions | **PASS** | per-step `MissionAuthority` decision; runtime refuses non-ALLOW | E62 gate optional, not default |
| G26 AOS reference agent | **PASS** | `cain/aos/missions.py`; `test_reference_missions_*` | — |
| G27 Three reference missions | **PASS** | `artifacts/e63/reference_missions.json`: 3/3 COMPLETED | synthetic/sample inputs |
| G28 Independent outcome verification | **PARTIAL** | offline verifier checks integrity + coverage; 3/3 bundles | not third-party, not semantic correctness |
| G29 Benchmark suite | **PASS** | `benchmark.py`; `artifacts/e63/benchmark.json` | synthetic workload |
| G30 Baseline comparisons executed | **PASS** | A/B/C implemented in the same file; 4 lengths | n=4, one seed |
| G31 Adversarial security tests | **PASS** | 34/34 blocked; `artifacts/e63/lab.json` | in-process, no network/model attacks |
| G32 Formal invariants tested | **PASS** | 22/22; Z3 unsat I3/I5/I10 | no TLA+/Alloy, no distributed refinement |
| G33 Cross-tenant isolation tested | **PASS** | A13, I17 | — |
| G34 Physical safety boundaries documented | **PASS** | `PHYSICAL_AND_HYBRID_AGENTS.md` | documentation only; no physical implementation claimed |
| G35 Open architecture interfaces documented | **PASS** | `OPEN_AGENT_ECOSYSTEM.md` | library contracts, no network API |
| G36 Public claims audited | **PASS** | `PUBLIC_TRUTH_AUDIT.md` | only advisory; no site changes deployed |
| G37 No critical secrets exposed | **PASS** | secret-pattern scan over new files; no keys added | scan is pattern-based, not a full audit |
| G38 Existing regression preserved | **PASS** | 27 E63 + 47 E62 + 35 E61 + 25 causal = **134 passed** | broader repository suites not run in full |
| G39 Reproducible local environment | **PASS** | CLI + `tests/test_e63_aos.py`; no new dependency | single-host, Python 3.14 |
| G40 Final evidence bundle | **PASS** | `artifacts/e63/*`; per-mission bundles with verifier | local only |

## Counts

- PASS: 32
- PARTIAL: 7 (G16, G20, G22, G23, G28; plus G03 note and G30 caveats are covered by PASS with notes)
- FAIL: 0
- BLOCKED: 0
- N/A: 0

A gate marked PARTIAL is not counted as PASS. The overall grade in `FINAL_REPORT.md` reflects that.

## Reproduction

```bash
python3 -m pytest tests/test_e63_aos.py -q
python3 -m pytest tests/test_e62_boundary.py tests/test_e62_bypass_lab.py -q
python3 -m pytest tests/test_e61_*.py -q
python3 -m cain.aos.cli catalog --json > /tmp/cap.json
python3 -m cain.aos.cli lab
python3 -m cain.aos.cli invariants
python3 -m cain.aos.cli missions --out /tmp/e63
python3 -m cain.aos.cli bench
```
