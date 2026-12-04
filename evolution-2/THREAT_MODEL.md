# PROJECT SOVEREIGN: CAIN-42 EVOLUTION 2 THREAT MODEL

## 1. Scope and System Assets
The protected assets in Evolution 2 include:
1. **Autonomous Tool Execution Interfaces**: MCP stdio, MCP SSE/HTTP, OS command execution, database queries.
2. **Cryptographic Identity Material**: Ed25519 node private keys, ephemeral action capability tokens, action envelopes.
3. **Audit Ledger & Evidence Records**: Append-only execution journal, Merkle checkpoint proofs, signed verdicts.
4. **Desktop GUI State**: Active desktop window focus, clipboard contents, screen buffers, input event streams.

## 2. Threat Actors & Capabilities

| Threat Actor | Access Level | Objective | Assumptions / Mitigations |
|---|---|---|---|
| **Compromised Agent** | Unprivileged application user | Execute unapproved tools, escalate authority, exfiltrate secrets | Bound by MCPGate, single-use action capability tokens, and policy compiler AST. |
| **Network Man-in-the-Middle** | Network transit tap | Replay permits, tamper with tool parameters | Mitigated by canonical RFC 8785 argument digests, Ed25519 signatures, and single-use nonces. |
| **Malicious Policy Drafter** | Natural language interface | Inject conflicting or permissive rules | Mitigated by untrusted draft tags, strict typed AST validation, and fail-closed compilation. |
| **Rogue / Byzantine Node** | Cluster participant | Forge consensus messages, cause split-brain | Mitigated by BFT quorum rules ($N \ge 3f + 1, Q = 2f + 1$), signed views, and WAL recovery. |
| **Host Attacker with Root Access** | Root OS privilege | Alter local ledger files, bypass cgroups | **LIMITATION**: Local ledger and kernel parameters cannot withstand a compromised host kernel. |

## 3. Threat Matrix & Defensive Invariants

```
+------------------------------------+------------------------------------+
| Threat Vector                      | Evolution 2 Defensive Control      |
+------------------------------------+------------------------------------+
| Parameter Mutation (TOCTOU)        | Canonical arguments digest bound   |
|                                    | in signed ActionEnvelope.          |
+------------------------------------+------------------------------------+
| Replay of Capability Token         | Single-use atomic nonce claim      |
|                                    | with TTL pruning in ActionEnvelopeGate |
+------------------------------------+------------------------------------+
| Algorithm Downgrade                | Strict algorithm suite checks;     |
|                                    | rejects weak or stripped suites.   |
+------------------------------------+------------------------------------+
| Context Compression Data Loss      | SemanticContextReducer preserves   |
|                                    | all security-critical facts.       |
+------------------------------------+------------------------------------+
| Heap Burst / Resource Exhaustion   | CainHeapFirewall state machine     |
|                                    | isolates suspicious workloads.     |
+------------------------------------+------------------------------------+
| Desktop Target Spoofing            | SemanticWindowTarget revalidation  |
|                                    | immediately prior to dispatch.     |
+------------------------------------+------------------------------------+
```
