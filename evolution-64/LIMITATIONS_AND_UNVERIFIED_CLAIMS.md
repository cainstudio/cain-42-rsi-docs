# Limitations and Unverified Claims — Evolution 64

If a statement is not supported by code and an executed check in `artifacts/e64/`, it is not claimed.

## Resolved in E64

| E63 weakness | Resolution | Evidence |
|---|---|---|
| No encryption at rest | AES-256-GCM for journal/checkpoints/memory, separate keyring, rotation/revocation | `tests/test_e64_aos.py::test_encryption_*` |
| No sandbox | bubblewrap: no net, ro repo, private workspace, caps dropped, rlimits, timeout | `sandbox_probes.json`; `test_sandbox_*` |
| Crash can duplicate an effect | execution intent + artifact reconciliation; reconciled steps are not re-run | `test_reconcile_*`, `test_runtime_does_not_rerun_*` |
| No external anchor (local) | Ed25519 receipts + separate-directory anchor chain | `test_anchor_*` |
| Memory UPDATE not trigger-blocked | **not fixed** — chain detects; UPDATE is legitimate for tombstone | `MEMORY_SECURITY.md` |
| Verifier trusts manifest | **not fixed** — requires off-host anchor | `EVIDENCE_TRUST.md` |
| Budget consumed while deciding | **not fixed** — conservative, documented | `RESOURCE_AND_BUDGET_GOVERNANCE.md` (E63) |
| Swarm per-child operation gap | **not fixed** — envelope only | `SWARM_GOVERNANCE.md` |
| Offsite replication | diagnosed (closed port / wrong key / full disk) and verified via 45.76.169.191 | `replication.json` |

## Not implemented

| Area | Reality |
|---|---|
| Real model providers | No credentials. Mock only. Gate G31 BLOCKED. |
| Off-host evidence anchoring | `RemoteAnchor` interface only. Gate G25 BLOCKED. |
| E62 identity gate on every AOS step | Optional, not default. Gate G36 PARTIAL. |
| Per-child operation authorization | Envelope at delegation; no per-call child token. |
| Collusion detection | Not modelled. |
| Risk-tiered independent verification | Not enforced by the runtime. |
| Seccomp / syscall filtering | Not applied; bubblewrap only does namespaces/caps. |
| Parallel execution | Plan expresses branches; runtime is sequential. |
| Automatic planning | Caller supplies the workflow. |
| Proactive daemon | Scheduler is a library and disabled by default; no process runs it. |
| Skill execution | A skill is a record, not a runnable procedure. |
| Cross-process journal coordination | Single-writer assumption. |
| Physical actuation | None. Safety boundary documented only. |
| Encryption of access logs/indexes | Content and provenance only. |
| Retention scheduler | `retention_days` stored, not enforced. |
| Third-party audit | None. |

## Unverified claims that must not be made

- "Production-ready", "certified", "independently audited".
- "Off-host anchored evidence".
- "SPIRE/OIDC/SCIM integrated" beyond E62's local labs.
- "Multi-model support".
- "Continuous/proactive agents".
- "Complete sandbox" or "kernel-level isolation against exploits".
- "All 75 products integrated" — 74 adapter-executable, 11 exercised in missions.
- "The agent learns" — no weights change.
- "Perfect memory" / "guaranteed completion".
- "The benchmark proves superiority" — it is a deterministic synthetic control harness.

## Known weak points a reviewer should probe

1. `Reconciliation` only observes a local artifact. A remote side effect with no local trace is `UNKNOWN` and
   must escalate; the runtime currently raises for an unreadable artifact, but a remote capability has no
   artifact at all and would look `NOT_EXECUTED`.
2. `RemoteAnchor.verify_live` always returns not-ok; nothing calls it by default.
3. `MissionAuthority` still consumes budget during a decision.
4. `MemoryFabric` UPDATE is not blocked; an attacker with the key can rewrite and recompute the chain.
5. `verify_e63_offline.py` trusts the manifest; a consistent rewrite passes locally.
6. The scheduler has no process; "proactive" is a data model.
7. Sandbox probe coverage is six modes; it is not a fuzzed escape test.
8. `G03` replication succeeded to one host; `207.246.66.130` is 100% full and `149.28.193.50` SSH is closed.
9. No test runs two kernels against one journal concurrently.
10. `i18` physical safety is a lexical check and a document, not a hardware test.

## Environment

Python 3.14.4, bubblewrap 0.8/0.9 (system), Docker daemon reachable, Z3 5.1.0, cryptography 50.0.2,
SQLite stdlib. Single host; no model credentials; no authorized off-host evidence destination.
