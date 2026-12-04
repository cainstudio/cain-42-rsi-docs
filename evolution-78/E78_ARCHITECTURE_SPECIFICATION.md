# Evolution 78 — Architecture Specification

## Layers
1. **Organizations** (`collective.py`) — 15 specialist organizations, signed specialist records,
   capability manifests, attenuated grants, smallest-sufficient team composition, conflict escalation,
   shared mission state with optimistic concurrency, real 1–16 thread benchmarks.
2. **Research** (`research.py`) — 100 real local experiments, primary/replication measurements,
   95% confidence intervals, encrypted research memory, reproducible findings bridged to governed
   collective memory. External literature retrieval is BLOCKED.
3. **Improvement** (`improvement.py`) — held-out evaluation, regression, adversarial checks, negative
   transfer guard, rollback, and mandatory human approval.
4. **Memory benchmarks** (`memory_bench.py`) — MemoryCraft loader and BM25 evidence retrieval on
   LoCoMo and LongMemEval with explicit metric validity checks.
5. **Distributed execution** (`distributed.py`) — worker leases, remote signed execution, checkpoint
   replication, SSH health. One development replica; network partition not tested.
6. **Governance** (`governance.py`) — 10 independent halt levels, signed identity, signed clearance,
   stale-worker fencing.
7. **ClawX** (`clawx.py`) — 15 authenticated local views, RBAC, tenant checks, live evidence verification.
8. **Evidence** (`collective_evidence.py`) — 20 fields, Ed25519 manifest, key rotation, RFC 6962 field
   tree, artifact hashes, standalone verifier.

## Invariants
- No model or organization grants authority.
- Registered agent identities are not concurrent processes.
- Research findings are reproduced, not “discovered”.
- Improvement is not promoted without a human.
- A remote ephemeral key is not an independent external trust anchor.
- A container is not a hardware VM.
