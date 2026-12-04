# Collective Intelligence

## Coordination

`ClaimBoard` implements decentralized discovery and claiming. Agents discover open tasks by field/capability,
claim with a lease, heartbeat, complete, or abandon. Bounds: claims per agent, attempts per task, delegation depth,
lease expiry, dependency gating. Conflicts are recorded, not hidden.

Measured simulation: 100 tasks, 20 agents, 100 claimed, 100 done, coordination efficiency 1.0, 0 conflicts
(one claim per task). Duplicate-claim and lease-expiry paths are covered by the 30-scenario lab.

## What it is not

A claim is **coordination state**, not authority. A claimed task still needs a CAIN grant and per-operation ticket.
There is no central planner prescribing every collaboration, and no agent can manufacture reputation: profile
updates require an independent verifier and carry `grants_authority:false`.
