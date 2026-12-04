# Security Audit

E70 lab: **40/40 blocked** — E69's 30 plus election/fencing/durability scenarios: exactly one leader, lease-expiry
successor, monotonic fencing, stale leader cannot lead, journal round-trip, non-leader refuses dispatch, duplicate
task submission idempotent, leader-kill failover no duplicates, cold restart no duplicates, endurance counter
separation.

Preserved: grants/tickets, replay prevention, attenuation, tenant isolation, memory authority firewall, evidence
integrity. Not covered: host reboot, kernel/etcd compromise, multi-host network partition, third-party red team.
