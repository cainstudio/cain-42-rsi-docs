# Security Model

## Boundaries

Parent (authority key, journal, memory, provider creds) ↔ worker process (grant, workspace, clean env) ↔
filesystem/network (bwrap optional).

## Controls

| Threat | Control | Residual |
|---|---|---|
| Worker impersonation | signed grant, unique id, pid registration | compromised authority key |
| Privilege escalation | attenuation, per-op checks | parent key compromise |
| Unauthorized child creation | workers have no fleet API | parent code bug |
| Credential leak to worker | explicit clean env; no DB/keyring | process introspection by same UID in process mode |
| Host read/network | bwrap mode | process mode has host access |
| Duplicate effects | dedupe + operation digest + reconciliation | remote effect without artifact |
| Replay | grant op digest seen set | whole-grant replay before revocation |
| Forged result | artifact hash, parent recompute | malicious parent |
| False completion | completion gate + independent verification | falsified records |
| Provider substitution | explicit execution class | misconfiguration |
| Tenant leak | per-tenant stores/tokens | shared token |
| Event tamper | chained ClawX + v4 verifier | manifest rewrite |
| Supervisor escalation | disabled + external authorizer | authorizer compromise |
| Fleet exhaustion | hard bound | many parents |

## Out of scope

Kernel/bwrap exploit, malicious Python package, same-UID worker reading parent files in process mode, physical
actuation, third-party audit, model prompt injection (no model in control).
