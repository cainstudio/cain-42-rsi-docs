# Security Audit

`artifacts/e71/security-lab.json`: **52/52 blocked** — E70's 40 plus model classification/credential checks, routing
authority, productivity arithmetic, 1M logical separation, five accepted missions, E70 recovery evidence, stale
leader, external-benchmark honesty, and a new **cross-mission grant binding** test.

Fixed during E71: idle workers from mission A could be selected for mission B; `authorize` now checks
`grant.mission_id == task mission`, and dispatch filters workers by mission. This was a real isolation defect, not a
theoretical one.

Remaining gaps: cross-host shared state, host reboot, remote provider credentials, third-party audit.
