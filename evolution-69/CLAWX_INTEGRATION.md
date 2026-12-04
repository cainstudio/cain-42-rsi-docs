# ClawX Collective Intelligence Command Center

Durable SQLite + content-addressed store extended with profiles, experiments, memory records, benchmarks and
collective decisions. API: `/api/collective` (alias `/api/workforce/collective`), plus existing workforce routes.
UI: `/collective.html` with cards, benchmark table, specialization, experiments, decisions and memory provenance.

Locally verified: `/api/collective` returned profiles 3, experiments 1, memory 1, benchmarks 5, decisions 120.
Tenant-scoped; read token required. **Not deployed**; production `/api/collective` is not enabled. No public demo
metrics are fabricated; the page is a projection of durable records.
