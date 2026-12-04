# Threat Model — CAIN AOS

## Assets

1. Mission integrity: the mission cannot be silently redirected or completed without evidence.
2. Protected effects: no unauthorized durable effect within the governed path.
3. Evidence integrity: the journal and artifact digests detect modification.
4. Memory confidentiality and integrity: tenant isolation, provenance, no authority.
5. Budget: no self-expansion.
6. Delegation: no child exceeds its parent.

## Trust boundaries

```
[ operator ] --contract--> [ kernel ] --decision--> [ runtime ] --call--> [ engine ]
                              |                         |                    |
                         journal file             workspace file       OS process
```

Assumed trusted: the operator supplying the contract, the host filesystem while the process runs, the Python
runtime, the engine packages installed by the operator.

Not trusted: the agent's proposal, engine output, memory content, a subagent's claim, the client that calls a
capability, a network peer.

## Threats and mitigations

| Threat | Mitigation | Residual risk |
|---|---|---|
| Agent writes its own completion | completion requires per-criterion evidence | operator can fabricate evidence; verifier checks integrity, not truth |
| Agent expands its budget | external authorizer with identity | a compromised authorizer callback can approve |
| Agent adds a capability | allowlist + eligibility | editing the contract requires operator access |
| Agent skips the state machine | literal transition map | a caller can construct `Mission` directly; API discipline required |
| Subagent exceeds parent | envelope subset check | per-child *operation* authorization is not implemented |
| False subagent completion | evidence string required | evidence is not verified by the swarm |
| Memory poisoning | regex quarantine + no authority | paraphrases bypass the regex |
| Memory substitution | hash chain detects | writer can recompute the chain |
| Cross-tenant read | tenant filter on every query | a direct SQL query bypasses the API; DB is not encrypted |
| Replay a decision | nonce + expiry + operation digest | decisions are in-process; no network replay surface |
| Duplicate effect on retry | executed-step skip + journal | a crash between effect and journal write can duplicate; not transactional with the engine |
| Journal edit | digest chain + triggers + pinned head | local attacker can rewrite file and pin |
| Checkpoint edit | digest | same |
| Compromised engine | exception → FAILED, no artifact | engine can still perform side effects before raising; no sandbox |
| Evidence omission | offline verifier step coverage | verifier only knows the plan it is given |
| Public overclaim | audit doc; honesty invariants | marketing text is outside code control |

## Out of scope

- OS/kernel-level compromise.
- A malicious Python package in the interpreter.
- Network attacks: AOS has no network surface.
- Model prompt injection: no model in the control path.
- Consensus/BFT attacks: AOS does not use consensus.
- Physical actuation.
- Side-channel attacks on SQLite or Python.

## The one sentence

Within a single process, on a host the operator controls, a mission cannot complete without recorded evidence
and an operation cannot execute without an `ALLOW` decision bound to its exact parameters; outside that boundary,
AOS prevents nothing.
