# E75 Architecture

```
OBSERVE (input, tests, traceback)         cain/aos/v75/generalizer.py
  ↓
UNDERSTAND (AST, function, failure class)
  ↓
HYPOTHESIZE (generic edit grammar)
  ↓
PLAN (beam search; depth/attempt/time budget)
  ↓
AUTHORIZE (E74 lifecycle; signed grant + single-use ticket)
  ↓
ACT (write patch, run tests through governed tools)
  ↓
MEASURE (project test + independent reference test)
  ↓
CRITIQUE (team/challenger; verifier disagreement)
  ↓
ADAPT (replan with the counterexample)
  ↓
VERIFY (E74 offline mission verifier; global verifier)
```

## Modules

| Module | Function |
|---|---|
| `generalizer.py` | AST edit grammar, oracle-guided beam search, timeouts |
| `models75.py` | local model proposer, sanitization, provider status |
| `memory75.py` | procedural operator memory and prior (negative result) |
| `skills75.py` | macro learning, sandbox test, transfer, poison/escalation rejection |
| `team75.py` | single vs team vs team+challenger |
| `missions75.py` | five governed missions on E74 lifecycle/evidence |
| `distributed75.py` | one governed cross-host task with remote ticket verification |
| `lab75.py` | 49 cognitive/authority scenarios |
| `evaluation75.py` | private held-out + frontier + ablation harness |

## Authority

The generalizer, model, memory, skill and team may propose. Only CAIN-42's deterministic policy and signed tickets authorize execution. A model's output is one candidate; tests decide. Memory never grants authority. A skill cannot deploy itself.
