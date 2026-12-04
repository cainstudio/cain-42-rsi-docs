# Emergency revocation

Scopes: agent, fleet, org. Revocation updates persistent status, appends an audit event, calls an
`enforcement_hook`, records acknowledgement and latency. A revocation that is not acknowledged is
reported as `acked: false`; it is not treated as enforced.

Boundary test: authorize a file write, revoke the org, then execute. The capability is refused
(`CAPABILITY_REVOKED`) and the protected file is unchanged. Measured org-wide revocation over
10,000 rows: 567 ms (database update + no remote propagation).

Offline/distributed propagation is **not implemented**; a disconnected enforcement node can keep a
valid capability until TTL expiry. Maximum stale window is the capability TTL (default 30 s for JIT,
300 s cap at the hosted gate).
