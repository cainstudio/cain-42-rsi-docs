# Evolution 70 — Architecture

```
etcd (leases, CAS, fencing, mission journal)
   │
coordinator A (leader)  coordinator B (standby)
   │  stable LeaderProxy (TCP)
node agent (reconnects on leader change)
   │  zygote → worker processes
E68 grants/tickets → execution → signed results → independent verification
   │
SQLite WAL durable mission state + evidence v5 + ClawX projection
```

A coordinator may dispatch only while it holds the etcd lease. The fencing token is the etcd revision; a successor
gets a higher token. A stale leader stops dispatching. Workers still need a grant and per-operation ticket; election
is not authority.
