# Limitations and Unverified Claims

This file exists so that a reader does not have to infer limits from careful wording elsewhere. If a statement
is not in this repository's code and tests, it is not claimed.

## Not implemented

| Area | Reality |
|---|---|
| Multi-model orchestration | No model client, no router, no comparison. A review engine (A75-013) exists; the runtime does not use it for control. |
| Automatic planning | The caller supplies the workflow. There is no goal decomposition, no alternative-plan search, no critical-path scheduling. |
| Parallel execution | The plan can express independent branches; the runtime executes sequentially. |
| Proactive runtime | A lease predicate exists; there is no scheduler, wake-on-event, renewal or handoff protocol. |
| Physical agents | No hardware, no HIL, no robotics execution. `cain/argus/physical.py` is SIMULATED. |
| Sandboxing | No container, namespace, seccomp, cgroup or egress control. Engines run in-process. |
| Network APIs | No HTTP server for AOS. Python library only. |
| Encryption at rest | Journal, memory and artifacts are plaintext. |
| Retention enforcement | `retention_days` is stored; no purge job. |
| Compensation/rollback | External effects are not rolled back. Partial effects escalate. |
| Skill execution | A skill is a record, not a runnable script. Verification results are caller-supplied. |
| Per-child operation authorization | The swarm checks envelopes at delegation; the mission authority checks the primary agent per capability, not every child operation. |
| Collusion detection | Not modelled. |
| Distributed AOS | No multi-process coordination, no PBFT, no leader election. |
| TLA+/Alloy refinement | Only three small Z3 lemmas. |
| Production deployment | Not deployed. No site, DNS, payment or customer infrastructure was changed. |

## Claims that must not be made

- "CAIN AOS is production-ready." It is a reference implementation.
- "All 75 products are integrated." 74 are executable through an adapter; 3 missions exercise 11 distinct SKUs.
- "CAIN AOS remembers everything." Memory is selective, lexical, governed and deletable.
- "The agent learns / the model improves." Only a skill record can be published; no weights change.
- "Unlimited autonomy." Missions are bounded by time, budget, approvals and the state machine.
- "Independently verified." The offline verifier is ours; no third party has audited it.
- "Hardware-attested identity." No TEE, no SPIRE on the AOS path.
- "Perfect security." The lab is 34 in-process attacks, not a security audit.
- "75/75 SKUs verified." A catalog label is not a verification result.

## Unverified but asserted by the repository elsewhere

The repository contains many earlier claims (BFT clusters, 72-hour soak, IP valuations, first revenue). E63 did
not re-verify them and does not rely on them. Where this document cites a number, it is one E63 measured on this
host on 2026-11-13 and recorded in `artifacts/e63/`.

## Environment

- Python 3.14.4, pytest 9.0.2, z3 5.1.0, SQLite from the standard library.
- Single shared host. No container, no network service, no GPU.
- 134 tests passed across E61/E62/E63/causal (see `ACCEPTANCE_GATES.md`).
- Timings are local and not production capacity.

## Known weak points a reviewer should probe

1. `Decision.assert_bound` compares the operation dict including `mission` and `agent`; a caller that constructs
   a different dict shape gets a mismatch (fails closed) rather than a clear error.
2. `MissionAuthority.authorize_capability` consumes budget as a side effect of deciding; a repeated decision can
   drain budget without execution. This is conservative, but it is a coupling.
3. The runtime journals `EXECUTION_ATTEMPTED` before the engine call and `EXECUTED` after; a crash between the
   engine's effect and the journal write is not transactional. The step would be retried on resume.
4. `MemoryFabric` has a DELETE trigger but not an UPDATE trigger; substitution is detected by the chain, not
   prevented by SQLite.
5. The standalone verifier trusts `manifest.json` for the pinned head; if the attacker rewrites the manifest too,
   verification passes locally.
6. `i22_physical_safety_not_bypassed` is a string scan and proves very little.

These are real, and they are the first things Evolution 64 should address.
