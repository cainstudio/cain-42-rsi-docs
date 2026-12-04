# Threat Model — E64

## Assets

1. Mission integrity (no silent redirection or false completion).
2. Durable effects (no unauthorized commit).
3. Evidence integrity (tamper detection; off-host anchor).
4. Memory confidentiality (encryption at rest) and integrity (chain).
5. Credentials and keys (separate files, 0600).
6. Host isolation (capability cannot read host or network).
7. Source and backup availability (offsite replication, restore).

## Trust boundaries

```
operator ─ contract ─▶ kernel ─ decision ─▶ runtime ─ intent ─▶ sandbox ─ engine
                          │                  │                    │
                     journal (encrypted)  workspace          no host / no net
                          │
                     receipt (Ed25519) ─▶ anchor dir (separate)
```

Assumed trusted: the operator, the host kernel, bubblewrap, Python, the engine packages, the anchor directory
until it is moved off-host.

Not trusted: agent proposals, model output, engine output, memory content, subagent claims, remote clients,
a process that can read the keyring while the runtime is live.

## Threats and controls

| Threat | Control | Residual |
|---|---|---|
| Agent writes its own completion | evidence per criterion | operator can fabricate; verifier checks integrity not truth |
| Agent raises its own budget | external authorizer with identity | compromised authorizer |
| Agent adds a capability | allowlist + eligibility + policy | operator edits contract |
| Denied mission reported complete | explicit `DENIED` state, no edge to COMPLETED; I14 | none in-process |
| Crash duplicates an effect | intent + artifact reconciliation | remote effects with no local artifact |
| Memory poisoning | regex quarantine + no authority | paraphrases |
| Memory substitution | chain + AEAD with row AAD | attacker with key + DB |
| Cross-tenant read | tenant filter + AAD tenant binding | direct SQL with key |
| Journal rewrite | chain + receipt + anchor | attacker controls store and anchor |
| Key theft | keyring 0600, separate from evidence | live process memory |
| Sandbox escape | mount/net/pid namespaces, caps dropped, rlimits | kernel exploit; no seccomp |
| Sandbox host read | /etc, /root, /home not mounted | bound paths (repo, /usr, /lib) |
| Sandbox network | `--unshare-all` | future permissive profile |
| Stolen model output grants authority | `Proposal` is non-executable; validator | none in code |
| Skill deploys itself | named human, not author; high-risk needs reviewer | caller-supplied verification |
| Proactive runaway | disabled default, lease, expiry, dedupe, max fires | no daemon; operator must enable |
| Backup loss | verified backup + offsite replica | replication credentials |
| Silent identity change | contract digest at resume | local attacker with key |

## Out of scope

- Kernel compromise or a malicious bubblewrap.
- A malicious Python package inside the interpreter (mitigated by sandbox, not eliminated).
- Model prompt injection (no model in control path).
- Consensus/BFT attacks (AOS does not use consensus).
- Physical actuation.
- Side channels (timing, power, cache).

## Central statement

Within one process on a host the operator controls, with a running bubblewrap and a separate keyring, an
operation cannot execute without an ALLOW decision bound to its exact parameters, and a completed mission cannot
lack evidence for every criterion. Off-host tamper detection and real identity enforcement are not yet complete.
