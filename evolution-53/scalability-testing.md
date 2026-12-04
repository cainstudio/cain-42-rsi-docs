# Scalability measurements (local, single process)

| Test | Result |
|---|---|
| inventory 1,000 | 0.009 s |
| inventory 5,000 | 0.060 s |
| inventory 10,000 | 0.123 s |
| first page query at 10k | 23.9 ms |
| authorization + execution | 230.6 decisions/s (1,000 decisions, 4.336 s) |
| bulk suspend 1,000 | 120.8 ms |
| org revocation (10k rows) | 567 ms |

Limits: in-process, no HTTP, no concurrent clients, one host. This does **not** demonstrate 10,000
concurrent active agents or multi-region capacity.
