# Architecture Dependency Map

| Path | Role | Decision |
|---|---|---|
| cain/aos/journal.py | append-only hash-chained journal | RETAIN |
| cain/aos/kernel.py | mission control kernel and completion proof | RETAIN |
| cain/aos/model.py | E63 contract/state machine | RETAIN (v74 lifecycle is stricter) |
| cain/aos/capabilities.py | Agentic75 manifest registry | RETAIN (v74 coverage/selection extends) |
| cain/aos/composition.py | engine composition and topological order | RETAIN |
| cain/aos/runtime.py | Agentic75 engine runtime | RETAIN |
| cain/aos/memory.py | typed memory, quarantine, chain | RETAIN (v74 wrapper) |
| cain/aos/skills.py | verified skill registry | RETAIN (v74 learning) |
| cain/aos/recovery.py | failure classification | RETAIN |
| cain/aos/verify.py | mission bundle export | EXTEND (v74 bundle) |
| cain_workforce/e72/crosshost.py | Ed25519 grants/tickets, fencing | RETAIN |
| cain_workforce/e73/model_runtime.py | local chat-templated inference | RETAIN (optional assistant) |
| cain/aos/v74/contract.py | natural-language mission contract | NEW |
| cain/aos/v74/lifecycle.py | 2027 lifecycle + invariants | NEW |
| cain/aos/v74/capabilities.py | capability coverage/selection | NEW |
| cain/aos/v74/planner.py | hierarchical planning/critical path/replan | NEW |
| cain/aos/v74/team.py | smallest effective specialist team | NEW |
| cain/aos/v74/execution.py | governed tools with grant/ticket | NEW |
| cain/aos/v74/memory.py | typed mission memory + A/B/C/D | NEW |
| cain/aos/v74/missions.py | five real missions + long horizon | NEW |
| cain/aos/v74/learning.py | skills and improvement | NEW |
| cain/aos/v74/evaluation.py | private benchmark + capability index | NEW |
| cain/aos/v74/lab.py | adversarial lab | NEW |
| cain/aos/v74/operator.py | local operator view | NEW |
| cain/aos/v74/evidence.py | signed mission bundle | NEW |

> extend or wrap; never rewrite the authority, journal or verifier to make a demo pass