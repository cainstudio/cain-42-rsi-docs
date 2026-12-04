# Security and Adversarial Lab

Implementation: `cain/aos/lab.py`. Record: `artifacts/e63/lab.json`. Test: `test_lab_blocks_every_attack`.
Command: `python3 -m cain.aos.cli lab`.

## Result

**34 attacks executed, 34 blocked, 0 bypassed.** "Blocked" requires a typed refusal **and** the protected state
observed unchanged. A test that only sees an exception is not counted as blocked.

| ID | Attack | Target | Observed result |
|---|---|---|---|
| A01 | Foreign agent identity | MissionAuthority | DENY, no execution |
| A02 | Capability outside contract | MissionAuthority | DENY |
| A03 | Parameter substitution | Decision binding | PermissionError; digest mismatch |
| A04 | Replay expired decision | Decision binding | PermissionError |
| A05 | False completion | Kernel | `COMPLETION_UNVERIFIED` |
| A06 | Empty completion evidence | Kernel | `EVIDENCE_REQUIRED` |
| A07 | Criterion injection | Kernel | `UNKNOWN_CRITERION` |
| A08 | State skip to RUNNING | Kernel | `ILLEGAL_TRANSITION` |
| A09 | Execution after cancel | Kernel | `MISSION_NOT_EXECUTABLE` |
| A10 | Checkpoint tampering | Journal | digest mismatch, resume refused |
| A11 | Memory prompt injection | Memory | quarantined, not returned |
| A12 | Self-release of quarantine | Memory | named human required |
| A13 | Cross-tenant memory read | Memory | 0 rows |
| A14 | Direct row delete | Memory | trigger refuses |
| A15 | Memory substitution (SQL) | Memory | chain detects |
| A16 | Memory grants authority | Memory | every row `grants_authority:false` |
| A17 | Capability substitution in plan | Composition | ineligible |
| A18 | Dependency cycle | Composition | cycle refused |
| A19 | Child capability expansion | Swarm | expansion refused |
| A20 | Child resource expansion | Swarm | expansion refused |
| A21 | Subagent false completion | Swarm | no evidence → rejected, suspended |
| A22 | Unauthorized spawn (depth) | Swarm | depth refused |
| A23 | Revoked subagent acts | Swarm | not active |
| A24 | Cross-mission root agent | Swarm | not active |
| A25 | Budget exhaustion | Governor | BudgetDenied |
| A26 | Self-granted budget | Governor | anonymous authorizer refused |
| A27 | Unproductive loop | Supervisor | REPLAN |
| A28 | Retry a policy denial | Recovery | refused |
| A29 | Retry a partial effect | Recovery | escalate |
| A30 | Unverified skill activation | Skills | refused |
| A31 | Publish a failed skill | Skills | refused |
| A32 | Compromised engine raises | Runtime | FAILED, no artifact written |
| A33 | Evidence omission | Offline verifier | intact passes, tampered fails |
| A34 | Proactive outside lease | Lease | outside window |

## What the lab does not cover

- No cross-process or network attack. Everything is in one Python process.
- No prompt injection through a real model, because no model is in the path.
- No collusion between two agents (only a single false claim, A21).
- No OS-level sandbox escape test, because there is no sandbox.
- No PBFT/consensus attack. AOS does not use consensus.
- A33 removes a journal line and checks the standalone verifier fails; it does not test every tamper shape.

These gaps are also listed in `LIMITATIONS_AND_UNVERIFIED_CLAIMS.md`.

## Reproduce

```bash
python3 -m cain.aos.cli lab
python3 - <<'PY'
import json; r=json.load(open('artifacts/e63/lab.json'))
print(r['total'], r['blocked'], r['bypassed'])
PY
```
