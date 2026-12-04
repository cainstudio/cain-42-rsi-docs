# Distributed Coordination

`cain_workforce/distributed.py`: `EtcdKV`, `LeaderElector`, `LeaderProxy`, `DistributedJournal`.

Measured (`artifacts/e70/ha-failover-process.json`): two coordinator processes; one leader; leader SIGKILLed;
follower acquired the lease; fencing token increased monotonically; proxy routed the reconnecting node; mission
COMPLETED; **0 duplicate results**; evidence VERIFIED; recovery **10.89 s**.

Split-brain prevention: etcd CAS create + lease; only the lease holder's guard returns true; a released/stale leader
returns false. Same-host shared SQLite only; cross-host shared state is PARTIAL.
