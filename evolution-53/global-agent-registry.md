# Global agent registry

SQLite `agents` table with indexes on `(org_id,status)` and `(org_id,fleet_id)`. Pagination is
bounded to 1000 per page. Immutable `agent_id`; `INSERT OR IGNORE` bulk registration.

Measured inventory registration: 1k 0.009 s, 5k 0.060 s, 10k 0.123 s; first page at 10k: 23.9 ms.
These are inventory numbers, not active-agent throughput.
