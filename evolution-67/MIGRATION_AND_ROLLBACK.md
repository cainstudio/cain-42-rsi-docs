# Migration and Rollback

## Compatibility

E67 is additive. No schema migration for journal, memory, queue, ClawX or evidence v2/v3. New v4 evidence files
are export-time only. Old verifiers accept v4 manifests for base checks; v4 bundles ship the v4 verifier.

## Enable features

- Fleet: import `DistributedFleet`; nothing starts automatically.
- Workers: `spawn` with `isolation="bwrap"` for isolation.
- Providers: set env vars; otherwise router refuses.
- ClawX: set tokens and restart the site; without tokens API is 404.
- Supervisor: construct with `enabled=True` and an external authorizer in an operator process.

## Rollback

- Code: `git checkout 9e8aa839` (E66 final) and restart affected services.
- ClawX: unset tokens; API returns 404. No mission files are served without the route.
- Workers: kill processes; grants expire; no durable worker registry.
- Evidence: v4 bundles are standalone; v3 verifier still reads them.
- Data: no destructive migration.

## Do not

Force-push, rewrite history, enable production daemons, or deploy without the checklist.
