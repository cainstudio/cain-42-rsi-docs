# Public Truth — E64

**Nothing in E64 was deployed to production.** No site, DNS record, payment system or customer infrastructure
was changed. This audit is guidance only.

## Status vocabulary used in this document

| Term | Meaning |
|---|---|
| Implemented | code exists and is exercised by tests |
| Tested locally | tests pass on this host |
| Simulation | model/mock/lab, not real infrastructure |
| Deployed | running in production (nothing in E64) |
| Independently verified | a third party checked it (nothing in E64) |
| Planned | design only |

## What can be said

- "E64 adds AES-256-GCM encryption at rest for the mission journal, checkpoints and memory, with a separate
  keyring, rotation and revocation."
- "Capability execution can run inside bubblewrap with no network, a read-only repository, a private workspace,
  dropped capabilities, rlimits and a timeout; the probes show host file read, network and repository write are
  blocked."
- "The mission state machine has explicit DENIED, SUSPENDED, RECOVERY_PENDING and VERIFICATION_FAILED states;
  DENIED cannot reach RUNNING or COMPLETED."
- "Execution intents plus artifact reconciliation prevent re-running a step whose artifact already exists."
- "Ed25519 receipts and a separate-directory anchor detect a journal rewrite; off-host anchoring is not
  configured."
- "A 240-run synthetic benchmark shows the AOS variant at 60/60 verified completion versus 0/60 for three simple
  baselines. This measures control behaviour on a deterministic harness, not intelligence or market superiority."
- "74 of 75 Agentic 75 engines are adapter-executable; `CAIN-A75-002` is not."

## What must not be said

| Do not say | Why |
|---|---|
| "Production-ready" | not deployed, no production identity gate, no monitoring |
| "Independently audited / certified" | no third party |
| "Off-host anchored evidence" | `RemoteAnchor` is BLOCKED |
| "SPIRE/OIDC/SCIM integrated" | E62 labs only; not wired to AOS by default |
| "Multi-model support" | mock provider only; real providers BLOCKED |
| "Proactive agents run continuously" | scheduler is disabled; no daemon |
| "The agent learns" | a skill record can be deployed; no weights change |
| "Complete sandbox" | no seccomp; kernel attack surface remains |
| "Universal capability integration" | 74 adapters run on their own sample records; 11 in missions |
| "Perfect memory" | selective, lexical, governed, deletable |
| "Zero risk" | see `THREAT_MODEL.md` and `LIMITATIONS_AND_UNVERIFIED_CLAIMS.md` |

## CAIN-45

E64 adds no CAIN-45 reference. The product remains CAIN-42. Legacy files with CAIN-45 in the repository were not
renamed; a site-wide rename is an owner decision and is out of scope.

## Recommended public sentence

> **CAIN AOS E64 (reference).** A governed mission runtime with deterministic authorization, encrypted mission
> storage, bubblewrap capability isolation, crash reconciliation, signed receipts and offline evidence
> verification. 18 invariants, 30 E64 tests, a 240-run synthetic benchmark. Not deployed, not independently
> audited; the identity gate and off-host anchoring are not enabled.

Any demo must link the limitations document alongside the claim.
