# Migration and Rollback

## Compatibility

E66 is additive. Existing tables and schemas are unchanged. New modules are imported only by new code paths.
`verify_e65_offline.py` now accepts v2 and v3 manifests; a v2 bundle still verifies.

## Data

No migration is required for journal, memory, queue or ClawX event stores. New evidence files are added at
export time. Existing v2 bundles remain valid.

## Enabling E66 features

1. **Child authorization / workers**: import `ChildAuthority` and `SpecialistPool`; existing missions do not
   use them until a caller does.
2. **Providers**: set environment variables (`OPENAI_API_KEY`, etc.) and call `providers.from_env()`. If unset,
   the empty router refuses to route.
3. **ClawX command center**: set `CLAWX_READ_TOKEN` (and optionally `CLAWX_INGEST_TOKEN`, `CLAWX_ADMIN_TOKEN`,
   `CLAWX_DEMO=1`), restart the site service, then open `/missions`. Without tokens the API is 404.
4. **Supervisor**: construct `MissionSupervisor(enabled=True, authorizer=<human>)` in an operator-run process.
   No daemon is started by this repository.

## Rollback

- Code: `git checkout 23544989` (E65 final) and restart the affected service.
- ClawX: unset tokens and restart; the API returns 404 again. No mission files are served without the route.
- Evidence: v3 bundles are standalone; E65 verifier still reads v2 bundles.
- Data: E66 writes only new ClawX files and optional evidence exports; no destructive migration. The E64
  backup/restore path remains the recovery mechanism.

## Do not

- Do not run a destructive migration.
- Do not rewrite shared history or force-push.
- Do not enable the supervisor or tokens in production without the deployment checklist.
