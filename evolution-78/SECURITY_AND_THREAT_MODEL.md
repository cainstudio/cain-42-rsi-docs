# Evolution 78 — Security and Threat Model

## Implemented and exercised
- Signed specialist records and attenuated grants.
- 10 halt levels: global, region, cluster, mission, sub-mission, agent, tool, credential,
  organization, execution environment.
- Missing, tampered and expired identity rejected.
- Signed recovery clearance; stale worker fencing.
- Model self-override refused.
- Memory AES-256-GCM, poison quarantine, temporal supersession, tenant/mission isolation.
- ClawX 401/403/RBAC and live signature/Merkle verification.
- Cross-host replay refused; induced partition failed closed and recovered.
- Sandbox remains the E77 bubblewrap boundary (host kernel shared; not a VM).

## Measured security evidence
- 10/10 kill-switch levels PASS.
- Partition drill: blocked=true, accepted_while_partitioned=false, recovered=true.
- Replay refused on second submission.
- ClawX tampered evidence rejected.
- Last-mile verifier catches an unsupported cloud class and missing Rekor record.

## Remaining threats
1. Same-project test authors and verifier authors.
2. Pinned key is local; out-of-band publication is not performed.
3. Remote anchor is append-only but same-admin-domain, no witness.
4. Remote worker key bootstraps TOFU.
5. No Rekor public timestamp.
6. No third-party audit, SOC 2 or penetration test.
7. Cloud provider call is blocked by billing; adapters remain unproven.
8. Hardware isolation absent.
9. Organization roles are software records, not independently operated entities.
10. No multi-region Byzantine coordination for the E78 mission fabric.
