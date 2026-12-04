# CAIN-2027 Architecture

## Layers

1. **Mission contract** (`cain/aos/v74/contract.py`) — objective, criteria, constraints, capabilities, authority,
   risk, deadline, budget, checkpoints, verification and delivery requirements.
2. **Lifecycle** (`lifecycle.py`) — 20-state machine, append-only journal, transition invariants and checkpoints.
3. **Capabilities** (`capabilities.py`) — 75-item Agentic 75 registry; catalogued != importable != integrated.
4. **Planning** (`planner.py`) — objective -> goals -> tasks -> verification -> delivery; topological order,
   critical path, uncertainty and a bounded replan version.
5. **Team** (`team.py`) — specialist roster; smallest effective team; producer and independent verifier differ.
6. **Execution** (`execution.py`) — deterministic policy, Ed25519 grant, single-use parameter-bound ticket,
   allowlisted tools, workspace confinement, no shell/network, action provenance.
7. **Observation / recovery** (`missions.py`, `lifecycle.py`) — expected vs observed, discrepancy, replan or recover.
8. **Memory** (`memory.py`) — typed mission memory over MemoryFabric; provenance, quarantine, contradictions,
   `grants_authority: false`.
9. **Skills / learning** (`learning.py`) — verified candidate skill; sandbox test; deployment requires external approval.
10. **Evaluation** (`evaluation.py`) — private exact-checker tasks and ten separate capability scores.
11. **Security** (`lab.py`) — adversarial scenarios against the authority and tool boundary.
12. **Operator** (`operator.py`) — local proposed/executed/verified/accepted view and controls.
13. **Evidence** (`evidence.py`, `scripts/evolution74/`) — signed mission and global bundles; offline recomputation.

## Authority path

```
contract -> policy ALLOW -> Ed25519 grant -> per-task Ed25519 ticket
         -> ticket signature/expiry/replay/params/fencing check -> tool
         -> observed effect -> journal -> independent verifier -> evidence
```

A model, memory, reputation, skill or plan may propose. None may authorize. `NO AUTHORIZATION -> NO EXECUTION`.
`NO VERIFICATION -> NO ACCEPTANCE`.

## Retained vs new

- Retained: E63 journal/kernel/memory/skills, E68/E72 grants/tickets/fencing, E73 local model runtime and evidence
  discipline, Agentic 75 engine packages.
- New: mission contract, 2027 lifecycle, capability coverage/selection, hierarchical planner, specialist team,
  governed tool executor, five real missions, learning/evaluation/security/operator/global evidence.
