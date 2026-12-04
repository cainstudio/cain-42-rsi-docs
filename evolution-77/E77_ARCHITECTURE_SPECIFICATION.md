# Evolution 77 — Architecture Specification

## Layers
1. **Phase 0 — Baseline** (`baseline_and_swarm_os.py`): branch ancestry, E76 verifier reproduction,
   module inventory and honest gap analysis.
2. **Phase I — Swarm OS**: 11 mandatory agent attributes, five topologies, Ed25519-signed root and
   attenuated child grants, expiry/revocation, durable messages, leases and stale-epoch fencing.
3. **Phase II — Durable missions**: SQLite WAL tasks, hierarchy, dependency waves, atomic claim,
   durable fencing counter, bounded retries, dead letters, cancellation, replanning, executor
   callback, independent verifier callback and deduplicated side effects.
4. **Phase III — Collective memory**: ten memory classes, eleven mandatory fields, AES-256-GCM at
   rest, quarantine, poisoning detection, supersession, temporal validity, tenant/mission filtering,
   selective forgetting.
5. **Phase IV — Agentic75**: explicit contracts, 75 engine executions and 75 governed mission tasks.
6. **Phase V — Models**: local HF runtime (real inference), cloud adapters, explicit BLOCKED
   states, token/latency/cost/provenance records.
7. **Phase VI — Sandbox**: bubblewrap namespaces, read-only system binds, private workspace, scrubbed
   environment, RLIMIT_CPU/FSIZE/AS/NPROC, timeout, no network. Container/gVisor/Kata/Firecracker are
   separately labelled and not claimed.
8. **Phase VII — Governance**: signed E62 identity tokens, eight halt levels, model self-override
   refusal, signed recovery clearance, durable fencing.
9. **Phase VIII — Mission intelligence**: seven epistemic tiers, causal graph, counterfactuals,
   deadline forecast, candidate improvement held for human approval.
10. **Phase IX — Scale**: 1M durable rows, real engine execution, 8-thread concurrency, control-plane
   agent ladder, SIGKILL recovery, 60-second wall-clock campaign.
11. **Phase X — ClawX (local)**: authenticated backend, 11 views, tenant checks, evidence verification.
12. **Phase XI — Evidence**: 17 fields, hash-chained events, RFC 6962 field tree, Ed25519 manifest,
    key rotation, artifact digests, standalone verifier.

## Non-negotiable boundaries
- Consensus and signatures **notarize**; they never authorize an action.
- A model, memory, reputation, skill or plan may propose; none may authorize.
- A task is not accepted from a declared success flag. It needs an independent re-execution record.
- 1,000,000 persisted rows are **not** 1,000,000 executed tasks.
- A bubblewrap namespace is **not** a hardware virtual machine.
