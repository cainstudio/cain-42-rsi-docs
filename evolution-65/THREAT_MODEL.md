# Threat Model — E65

## Assets

1. Mission contract and identity.
2. Durable effects and their uniqueness.
3. Evidence integrity and availability.
4. Memory confidentiality/integrity.
5. Authority and identity (E60/E61/E62).
6. ClawX tenant data and event ordering.
7. Source and backups.

## Boundaries

```
operator ─▶ kernel/authority ─▶ runtime ─▶ queue ─▶ worker ─▶ sandbox (optional)
                │                  │                                  │
            journal           checkpoints                        effect/artifact
                │
          evidence bundle ─▶ verifier
                │
          ClawX stream ─▶ HTTP (token, tenant) ─▶ browser (read-only)
```

Assumed trusted: operator, host kernel, Python, the anchor directory, the token holders.
Not trusted: agent/model output, engine output, memory content, subagent claims, remote clients, an attacker
with the keyring while the process runs.

## Threats and controls

| Threat | Control | Residual |
|---|---|---|
| Mission hijack (foreign agent) | contract agent binding | operator edits contract |
| Silent objective change | contract versioning + external approver + digest at resume | approver string not identity-verified |
| Goal drift | lexical detector → REPLAN | sophisticated drift may pass |
| Duration → authority | contract unchanged by elapsed time; per-step decisions | none in code |
| Worker crash duplicates a task | lease + dedupe key | at-least-once |
| Duplicate side effect | dedupe + intent reconciliation | remote effects without local artifact |
| Queue starvation/dead letter | attempts + DEAD state | no alerting |
| Memory poisoning | quarantine + no authority | paraphrases |
| Memory substitution | chain + AEAD AAD | attacker with key + DB |
| Revoked identity commits | revocation hook / E62 gate | gate not E2E |
| Expired lease executes | lease check before every step | in-process only |
| Model overrides decision | `Proposal` non-executable | none in code |
| Skill expands permission | `required_authority` check + deployment approval | caller-supplied tests |
| ClawX forged event | ingest token + class validation + chain | token theft |
| ClawX duplicate event | event_id dedupe | client must reuse id |
| ClawX tenant leak | per-tenant directory + header check | shared read token |
| ClawX display grants authority | no authority code path; I17 | UI bugs cannot authorize |
| Evidence omission | file digests + verifier coverage | manifest rewrite |
| Signing key revoked | receipt verification fails | key theft before revocation |
| Cross-tenant memory | tenant filter + AAD | direct SQL with key |
| Host restart | queue + checkpoint + lease reclaim | no auto-supervisor |
| Budget exhaustion | BudgetDenied + PAUSE | only some dimensions enforced |
| Infinite recovery loop | retry bounds + dead letter | supervisor thresholds are heuristic |

## Out of scope

Kernel/bwrap compromise, malicious Python package, model prompt injection (no model in control), consensus/BFT
(AOS does not use it), physical actuation, side channels.

## Central statement

Within one process and its stores, a mission cannot complete without evidence, an operation cannot execute
without an ALLOW decision, and a display operation cannot authorize anything. Off-host anchoring and end-to-end
workload identity remain incomplete.
