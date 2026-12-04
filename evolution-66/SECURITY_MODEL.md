# Security Model — E66

## Trust boundaries

```
operator ─▶ kernel/authority ─▶ child grants ─▶ workers ─▶ handlers/capabilities
               │                    │
           journal/memory      per-op authorization
               │
         evidence v3 ─▶ offline verifier
               │
         ClawX stream ─▶ HTTP (token, tenant, role) ─▶ browser (read-only)
```

Assumed trusted: operator, host kernel, Python, keyring, token holders.
Not trusted: agents/models, engine output, memory content, worker claims, remote clients.

## Threats and controls

| Threat | Control | Residual |
|---|---|---|
| Unauthorized worker execution | child grant + per-op check | compromised authority key |
| Parent-child escalation | attenuation | operator-issued parent grant |
| Identity substitution | grant binds child; mission binds agent | string ids, not workload certs |
| Colluding agents | duplicate-digest/conflict evidence | not proof; no statistical claim |
| Memory poisoning | quarantine + no authority | paraphrases |
| False completion | completion gate + determination | falsified evidence records |
| Forged evidence | digests/chains; v3 verifier | manifest rewrite |
| Evidence replay | event ids, nonces, operation digests | copied whole bundle |
| Lease theft | owner check on complete/fail | `adopt` trusts caller |
| Stale checkpoint | digest + contract identity | local rewrite with key |
| Duplicate side effects | intent + reconcile, dedupe | remote effect without artifact |
| Cancellation race | `assert_executable` per step | in-flight call not killed |
| Budget bypass | governor + child op budget | unenforced dimensions |
| Provider substitution | explicit execution class; no silent mock | misconfigured spec |
| Model override | proposal non-executable | none in code |
| Tenant failure | per-tenant stores + filters | shared token |
| Event tamper | ClawX chain + verifier | full rewrite |
| Recovery bypass | reconcile before execute; reauthorization | remote effects |
| Objective manipulation | immutable contract + external amendment | approval string |
| High-risk bypass | tier gates + independent verifier | verifier identity strength |
| Daemon escalation | disabled by default; external authorizer | authorizer compromise |
| Credential leak | env-only, redaction, no evidence | process memory |
| DB rollback | hash chains | rollback of whole store+anchor |
| Off-host anchor substitution | BLOCKED | local anchor only |

## Out of scope

Kernel/bwrap compromise, malicious Python package, model prompt injection (no model in control), consensus/BFT,
physical actuation, side channels, third-party audit.
