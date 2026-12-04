# PROJECT SOVEREIGN: CAIN-42 EVOLUTION 2 ARCHITECTURE
## Cryptographic Provenance, Policy Compilation, Runtime Containment, Fault-Tolerant Recovery, and Desktop Governance

### 1. Executive Summary & Core Invariant
Evolution 2 continues from Foundation Zero (Evolution 1), integrating five concrete security modules into the CAIN-42 JIT formal verification and execution pipeline:

```
AGENT PROPOSES → CAIN VERIFIES AND DECIDES → MCPGATE ENFORCES → SYSTEM EXECUTES → SIGNED EVIDENCE RECORDS
NO VALID AUTHORIZATION → NO PROTECTED EXECUTION
```

### 2. Architecture Map & Subsystem Boundaries

```mermaid
flowchart TD
    subgraph ProposedAction ["Phase 1: Proposal & Ingestion"]
        Agent["Autonomous Agent"] -->|JSON-RPC Tools/Call| Proposal["Action Proposal (cain.action.v2)"]
        Proposal --> IdentityCheck["M3: W3C DID & PQC/Ed25519 Identity (cain_crypto_identity.py)"]
    end

    subgraph VerificationPath ["Phase 2: JIT Verification & Decision"]
        IdentityCheck --> PolicyCheck["M4: Typed Policy AST & Compiler (cain_policy_compiler.py)"]
        PolicyCheck --> ContextReducer["M4: Semantic Context Reducer"]
        ContextReducer --> FormalGate["Z3 SMT Solver Gate (cain/formal/z3_solver_gate.py)"]
        FormalGate -->|PROVED| PermitIssuer["Permit Issuer (ActionCapabilityToken / ActionEnvelope)"]
        FormalGate -->|REFUTED / UNKNOWN / TIMEOUT| FailClosed["Fail-Closed Boundary (DENY)"]
    end

    subgraph EnforcementBoundary ["Phase 3: Enforcement & Boundary Interposition"]
        PermitIssuer --> GateKeeper["Cross-Module Action Envelope Gate (cain_action_envelope.py)"]
        GateKeeper --> HeapFW["M5: Native Rust Heap Firewall (cain_heap_firewall.rs)"]
        GateKeeper --> DesktopBridge["M7: Desktop Governance Bridge (cain_desktop_bridge.py)"]
        GateKeeper --> PodSandbox["M6: Containment Pod (cain-containment-pod.yaml)"]
    end

    subgraph ConsensusRecovery ["Phase 4: Fault Tolerance & Evidence"]
        PodSandbox --> FailoverDaemon["M6: BFT Failover Daemon (cain_failover_daemon.py)"]
        FailoverDaemon --> Ledger["Append-Only Merkle-Anchored Ledger (AppendOnlyLedger)"]
        Ledger --> EvidenceNotary["Signed Checkpoints & Evidence Bundle"]
    end
```

### 3. Module Breakdown

#### Module M3: Cryptographic Identity & Provenance (`cain_crypto_identity.py`)
- **Identity Model**: W3C Decentralized Identifiers (`did:cain:<tenant>:<principal>`) with explicit key IDs (`kid`), rotation chains, and revocation timestamps.
- **Cryptographic Signatures**: Ed25519 (via `cryptography`) with canonical RFC 8785 JSON encoding (via `cain45.canon`).
- **PQC / Hybrid Architecture**: Supports hybrid classical and post-quantum signing (`Ed25519` + `ML-DSA-44` / FIPS 204). Fails closed when required PQC library is unavailable; strictly forbids mock/simulated random bytes.
- **Append-Only Ledger**: SHA-256 hash chaining ($H_k = \text{SHA256}(H_{k-1} \parallel \text{CanonicalBytes})$) with RFC 6962 binary Merkle root trees.

#### Module M4: Policy-as-Code & Context Reduction (`cain_policy_compiler.py`)
- **Typed AST**: `PolicyAST`, `PolicyRuleAST`, `TargetAST`, `ResourceLimitsAST`, `GovernanceScopeAST`.
- **Precedence & Conflicts**: Strict rule precedence where `DENY` unconditionally overrides `ALLOW`. Identical conflicting rules trigger `PolicyConflictError`.
- **Drafting Boundary**: Natural language input is strictly an untrusted drafting aid (`is_trusted_executable=False`).
- **Semantic Context Reducer**: Retains all authorization-critical facts (`DENY_RULE`, `REQUIRE_APPROVAL`, `ARGUMENTS_DIGEST`, `STATE_TRANSITION`, etc.) while reducing conversational chatter.

#### Module M5: Runtime & Heap Defense (`cain_heap_firewall.rs` & `cain_heap_firewall.py`)
- **Rust Native Substrate**: Implemented in safe Rust and compiled to `libcain_native_enforcer.so`.
- **State Machine**: 5-state automaton: `Clean` → `Monitoring` → `Suspicious` → `Quarantined` → `Terminated`.
- **Enforcement**: Blocks burst memory allocations, limits tool load counts, enforces loads/sec rate limits, and triggers fail-closed quarantine.

#### Module M6: Container Containment & BFT Recovery (`cain-containment-pod.yaml` & `cain_failover_daemon.py`)
- **Container Sandbox**: Non-root UID 10001, `readOnlyRootFilesystem: true`, `allowPrivilegeEscalation: false`, all capabilities dropped (`drop: ["ALL"]`), `RuntimeDefault` seccomp, explicit egress network policy.
- **Kernel cgroups v2 Audit**: `verify_cgroups_v2_containment()` programmatically verifies sysfs parameters (`cpu.max`, `memory.max`, `pids.max`).
- **BFT Failover Protocol**: Quorum consensus ($N \ge 3f + 1, Q = 2f + 1$) across view changes, invalidating ephemeral authorizations across failover boundaries.

#### Module M7: Desktop Governance Bridge (`cain_desktop_bridge.py`)
- **Semantic Mediation**: Mediates click, typing, clipboard, and screenshots. Authorizes target application name, window title, process ID, and UI role (not pixel coordinates alone).
- **Anti-TOCTOU**: Revalidates active window state immediately prior to action dispatch.
- **Human Confirmation**: Enforces mandatory operator approval for terminal sessions, security settings, credential managers, and destructive filesystem actions.
