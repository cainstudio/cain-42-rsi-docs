# CAIN AOS Reference Implementation

Implementation: `cain/aos/missions.py`. Test: `test_reference_missions_complete_and_verify_offline`.
Record: `artifacts/e63/reference_missions.json`.

Working name: **CAIN Agentic Operating System — CAIN AOS**. It is a reference architecture, not an
operating-system kernel.

## The 20-step demonstration, mapped

| Step | Where |
|---|---|
| 1 User supplies a complex mission | `run_mission(kind)` objective |
| 2 CAIN creates a mission contract | `MissionContract(...)` + `kernel.create` |
| 3 Planner decomposes | caller supplies the workflow; `CompositionEngine.compose` orders it |
| 4 Capability engine discovers products | `CapabilityRegistry.from_agentic75()` |
| 5 CAIN authorizes capabilities | `MissionAuthority.authorize_capability` per step |
| 6 Runtime creates a dependency graph | `CompositionPlan` |
| 7 Specialist agents receive assignments | `SwarmRuntime` (model available; the reference missions use one agent) |
| 8 Memory retrieves prior experience | `MemoryFabric.query` (the reference missions write, and retrieval is available) |
| 9 Agents execute tasks | `GovernedRuntime.execute` → real engine adapters |
| 10 Observations update state | effect observer + journal |
| 11 Errors trigger diagnosis | `RecoveryEngine` / runtime `FAILED` |
| 12 Planner revises workflow | `REPLANNING` state; the reference missions do not force a replan |
| 13 Budgets enforced | `ResourceGovernor.consume` |
| 14 CAIN revalidates consequential operations | per-step decision; optional E62 gate |
| 15 Independent verification | completion criteria + offline bundle verifier |
| 16 Journal records events | `MissionJournal` |
| 17 Final deliverable | JSON artifacts per step |
| 18 Recovery checkpoint saved | `kernel.checkpoint` after each step |
| 19 Verified lessons → skills | `SkillRegistry` (tested separately; not automatic in the missions) |
| 20 Offline verifier checks the record | `verify_e63_offline.py`, exit 0 |

Steps 7, 8 (retrieval), 12 and 19 are available but not exercised in the reference runs as described.
They are tested in unit tests, not in the end-to-end missions. This is stated rather than fudged.

## Mission A — software engineering

Plan: CAIN-A75-024 coding gate → A75-009 R&D change → A75-010 failure-driven improvement → A75-054 trace bench.
Result: 4/4 executed, COMPLETED, offline `RESULT: VERIFIED`.

## Mission B — research and analysis

Plan: CAIN-A75-005 research provenance → A75-032 retrieval provenance → A75-004 proof-carrying change.
Result: 3/3 executed, COMPLETED, offline `RESULT: VERIFIED`.

## Mission C — multi-agent business workflow

Plan: CAIN-A75-063 chat approval → A75-022 wallet mandate → A75-006 swarm delegation → A75-026 signed deliverable.
The wallet mandate requires a named human approval (`approval_requirements=["capability:CAIN-A75-022"]`).
The first execution stops at `WAITING_FOR_APPROVAL`; `kernel.approve(..., approver="human:dana")` records the
approval; the second execution runs the remaining step and skips the two already executed.
Result: 4/4 executed, approved true, COMPLETED, offline `RESULT: VERIFIED`.

## What the engines actually do

Each adapter calls the engine's own `review(records)` or `attest(run)` with the engine's own `samples.py`
record. The engine recomputes its checks and returns a signed record with a verdict. The mission writes that
record to the workspace. The mission does not assert that the sample represents a real system; it asserts that
the control path executed a real engine and recorded what it returned.

## Reproduce

```bash
python3 -m cain.aos.cli mission software_engineering --out /tmp/e63-a
python3 -m cain.aos.cli mission research_analysis --out /tmp/e63-b
python3 -m cain.aos.cli mission multi_agent_business --out /tmp/e63-c
python3 -m cain.aos.cli verify /tmp/e63-c/evidence
```

## Honest limits

- Synthetic inputs and sample records only.
- One agent in these runs; the swarm is tested separately.
- No remote model, no external service, no production data.
- The offline verifier checks integrity and coverage, not correctness of the engine's verdict.
