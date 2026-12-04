# Multi-tenant isolation

Tenant is resolved from the authenticated actor; no API accepts a caller-supplied org as proof.
Every query includes `org_id`. Cross-tenant reads, transitions, enrollment and bulk operations are
tested and refused. A forged token for another org fails authentication.

Residual risk: one SQLite file, one process; there is no database-per-tenant or row-level security
at the storage layer, so a compromised process has all tenants' data. Marked as a limitation.
