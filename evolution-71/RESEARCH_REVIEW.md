# Research Review

E71 reuses the verified E69 review (Agensh, VeriHarness, MINTEval/LongMINT, MAS-Orchestra; LAMaS withdrawn and not
adopted) and E70 infrastructure review (etcd leases/CAS; PostgreSQL deferred; durable execution deferred).

New E71 decisions:
- Model routing uses measured quality/latency, not parameter count.
- Productivity counts execute + verification + model time, never idle process time.
- Cross-mission grant binding is mandatory; mission identity is part of authorization.
- External benchmark remains BLOCKED rather than fabricated.
