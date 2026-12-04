# Evolution 57 — forensic baseline

Date 2026-11-12. Machine-readable probes: `artifacts/evolution-57/report.json` → `baseline_probes`.

## What already exists (checked by running it, not by reading its docs)

| Area | Code | Status here |
|---|---|---|
| Multi-dimensional authority budget + attenuation | `cain/authority/budget.py` (+ `graph.py`, `prover.py`) | tests/authority pass (part of 79 passing with action_commit/causality/E10); **reused** by E57 |
| Authority graph | `cain/authority/graph.py` | in-memory nodes/edges, anomaly detection; **not cryptographically linked** |
| Delegation graph | `cain/mission_control/delegation.py` | in-memory; not signed per hop |
| Single-action commit monitor | `cain/action_commit/reference_monitor.py` (E7) | revalidates policy version, a caller-supplied revocation list and the action digest; **no transaction around check+effect**, no chain/approval-epoch/resource-version recheck |
| Execution chains + observer | `cain/execution_chain/` (E10) | manifests, capability attenuation, coordinator |
| Accountability graph | `cain/causality/` | "why did it happen" contribution analysis; not an authorization path |
| E51–E56 | protocol/runtime, evidence log, control plane, federation, assurance | see E56 baseline |

## Trace of a real operation (E51 path) and where authority can be lost

`GovernanceRuntime.authorize` → `hosted_capability.issue_capability` → `GovernanceRuntime.execute` → `verify_capability` + `consume` → `SyntheticWorld.apply`.

| Point | Risk | Evidence |
|---|---|---|
| `Action.delegation_chain` | a list of strings asserted by the caller; `_delegation_problem` checks only the first entry and length, nothing is signed | code reading (`cain/governance/runtime.py`) |
| `ControlPlane.check_delegation` | ignores revocation of the delegate agent and of parent delegations | E56 probe, re-run here: still reproduces |
| `parse_request` | accepts any schema/protocol version as v1 | E56 probe, still reproduces |
| E7 `ActionCommitReferenceMonitor.commit` | nonce is checked before `execute_fn` and recorded after it: **two concurrent commits of one single-use authorization both execute** | `baseline_probe.e7_concurrent_replay`: 20/20 trials double-executed |
| Approvals (E51) | in-memory `approvals` dict, lost on restart | code reading |
| Task context | no layer keeps task-wide state across agents, so a combination split across sub-agents is invisible | design gap; E57 scenario `prohibited_combination_across_agents` |

## Decision

Extend rather than replace: E57 reuses `cain.authority.budget` for attenuation (loaded by file path because importing `cain.authority` pulls ~850 modules in 1.9 s) and adds a new package `cain/causal_authority/` for what no existing layer does — a signed, hash-linked lineage graph, task-wide trajectory + information-flow state, and a commit boundary that revalidates inside the same database transaction as the effect. The E7 race and the E56 control-plane findings are reported, not patched, here: both sit in security-sensitive code that needs the owner's approval process (E56).
