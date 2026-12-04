# Fleet management

Fleets are org-scoped collections. Bulk operations:
- preview before apply;
- whole-batch scope validation (any out-of-tenant id refuses the batch);
- batch limit 1000;
- idempotent (already suspended/revoked skipped);
- one audit event.

Measured bulk suspend of 1000 agents: 120.8 ms.
