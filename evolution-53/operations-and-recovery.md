# Operations and recovery

Backup: copy the SQLite database and the audit log; verify `audit_valid` after restore. Revocation
runbook: revoke scope → check `acked` → confirm a protected execution is refused at the boundary →
record the latency. Policy rollback: set a new higher version (never edit history). Key rotation:
issue new tokens; old ones expire. Incident: preserve the database, do not delete rows.
