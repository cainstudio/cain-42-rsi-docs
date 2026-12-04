# Evolution 70 — Research Review

E70 reuses the verified E69 review (Agensh, VeriHarness, MINTEval/LongMINT, MAS-Orchestra; LAMaS withdrawn and not
adopted) and adds infrastructure references:

| Area | Decision |
|---|---|
| etcd v3 leases/CAS | **Adopted** for leader election, fencing and journal; real local cluster used |
| PostgreSQL | **Deferred**: not installed; SQLite WAL + etcd journal used for same-host HA |
| Jamjet durable execution | **Deferred**; E68 missions/leases/checkpoints already exist |
| LAMaS latency claim | **Rejected**: paper withdrawn; only generic redundancy elimination retained |
| Agent memory cost characterization | Adopted for worker-hour/productive-hour separation |

No external code copied. No claim that same-host HA equals multi-host HA.
