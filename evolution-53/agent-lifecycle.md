# Agent lifecycle

States: CREATED, REGISTERED, ENROLLING, ACTIVE, DEGRADED, SUSPENDED, QUARANTINED,
REVOCATION_PENDING, REVOKED, RECOVERING, RETIRED, UNKNOWN. Illegal transitions raise and are not
logged as success. Every transition appends to the hash-chained audit log.

An agent that cannot establish current status must be treated as non-authoritative; revocation
overrides stale local status at the capability boundary.
