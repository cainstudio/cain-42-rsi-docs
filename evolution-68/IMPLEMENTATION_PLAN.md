# Implementation Plan (executed)

1. **Baseline** — verified `68ab9041`, E67 counts, host capacity, remote reachability.
2. **Scale blocker** — measured 106 MB RSS/worker with exec; implemented pre-fork COW workers and **PSS**
   measurement, batched before reader threads to avoid fork-with-threads hazards.
3. **Scale tests** — 250, 500, 1,000 real processes; tasks on each; recorded startup, PSS, failures.
4. **Scheduler** — host registry, least-loaded placement, in-flight and token-bucket backpressure.
5. **Multi-host** — self-contained remote worker script, SSH launch, grant upload, artifact fetch, cleanup.
6. **Durable evidence** — SQLite index with chained events, content-addressed artifacts, bundle index,
   retention, tenant isolation.
7. **ClawX** — public demo route behind an explicit flag; no production token changes.
8. **Off-host anchor** — SSH append + read-back + signature verification; documented same-domain limit.
9. **Endurance** — 1,000 workers for 15–20 s; actual timestamps and aggregate worker-hours.
10. **Verification** — 9 E68 tests, 36 invariants, 171 lab scenarios, gate registry, docs.
11. **Commit + replicate** after evidence generation.

Not attempted: real provider (no credentials), 5,000 workers (memory), 1–168-hour missions (no dedicated host).
