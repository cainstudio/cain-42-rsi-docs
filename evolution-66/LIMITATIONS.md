# Limitations — E66

## Not implemented

- Real model provider (no credentials/endpoint configured).
- Real E62 issuer registry end-to-end (structural profile only).
- Off-host evidence anchoring (no authorized destination).
- Process-per-worker isolation; workers share one process and keyring.
- Parallel worker execution (concurrency is a bound, not a scheduler).
- Remote-effect reconciliation (local artifacts only).
- Actual 1/24/72/168-hour soaks.
- Monetary cost accounting with a real provider.
- Per-worker memory/credential isolation.
- Statistical collusion detection (structural duplicates/conflicts only).
- Independent high-risk verifier as a separate organisation/process; identity is a string.
- Production deployment.

## Deceptive claims to avoid

- "100% accurate collusion detection." It is duplicate/conflict evidence.
- "Real provider integration." No real provider ran.
- "End-to-end identity." The gate is required structurally, not exercised with a real issuer.
- "10,000-hour mission." Virtual clock.
- "24-hour soak." Not run.
- "Production ClawX." Tokens unset; not deployed.
- "All 75 integrated." 74 adapters; 11 exercised.
- "Worker isolation." None beyond in-process authorization.
- "Autonomous approval." High-risk work needs a named human.

## Known weak points

1. `adopt` cannot prove the previous worker is dead.
2. Child grant signature excludes `ops_used`; usage is mutable and not signed.
3. ClawX uses shared tokens, not per-user accounts.
4. Graph `ready()` has no priority/deadline scheduler.
5. `verify_e66_offline.py` trusts the manifest; local rewrite passes.
6. Provider cost accounting is not billing.
7. The HTTP adapter retries can duplicate a non-idempotent provider request; providers must be treated as
   read-only proposal generators.
8. Evidence v3 duplicates v2 data; bundle size grows.
