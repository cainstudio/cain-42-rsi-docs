# PROJECT SOVEREIGN: CAIN-42 EVOLUTION 2 LIMITATIONS & BOUNDARY CONDITIONS

## 1. Truth in Advertising: Stated Security Boundaries

1. **Local Application Ledger Physical Immutability Limitation**:
   - The local append-only ledger (`AppendOnlyLedger`) enforces cryptographic hash chaining and Merkle trees in software.
   - It is **NOT** physically immutable against an attacker who gains root operating system access, storage write access, or access to the host's private signing keys.
   - For court-admissible multi-party non-repudiation, an external Byzantine consensus anchor (`ExternalAnchorInterface`) or WORM hardware notary must be active.

2. **V8 Heap Introspection Limitation**:
   - The native heap firewall (`cain_heap_firewall.rs`) enforces observable allocation budgets, tool load frequencies, and process-level memory quotas (`RLIMIT_AS`).
   - It does **NOT** inspect internal V8 heap pointers or guarantee prevention of arbitrary memory corruption exploits inside an un-sandboxed V8 isolate without deep embedder hooks or microVM process boundaries.

3. **Linux Kernel cgroups v2 Enforcement Limitation**:
   - The Kubernetes manifest `cain-containment-pod.yaml` declares CPU, memory, and PID limits.
   - A manifest declaration is only an intent declaration. On bare metal hosts without cgroup v2 controller delegation or root privileges, limits are not applied by the kernel.
   - Our runtime check `verify_cgroups_v2_containment()` explicitly detects and reports whether containment parameters are actually active on the host sysfs.

4. **Desktop Bridge Bypass Boundary**:
   - The desktop governance bridge (`cain_desktop_bridge.py`) mediates automation calls routed through its API.
   - It cannot prevent an agent with unrestricted subshell or OS-level socket access from writing directly to X11 displays, `/dev/uinput`, or Wayland compositors outside the mediation path.
   - Desktop automation MUST be paired with containerized sandbox boundaries preventing raw device access.

5. **Post-Quantum Cryptography (PQC) Status**:
   - Hybrid classical + post-quantum architecture (`cain-hybrid-ed25519-mldsa44`) is specified and designed with strict downgrade resistance.
   - On Python 3.14 on Linux without `liboqs` C-libraries installed, pure ML-DSA signing is marked **BLOCKED** and fails closed (`PQC_BACKEND_UNAVAILABLE`).
   - Ed25519 is **IMPLEMENTED AND TESTED** as the active classical production cryptographic algorithm.
