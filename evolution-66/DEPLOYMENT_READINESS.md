# Deployment Readiness — E66

**E66 is not deployed and is not authorized for production deployment.**

## Current production state (unchanged)

| Item | Value |
|---|---|
| Gateway active since | 2026-11-13 15:35 UTC (before E65/E66) |
| Sites | cainstudio.online 200, clawx.click 200 |
| ClawX mission tokens | unset → `/api/missions*` returns 404 on production |
| Proactive daemon | not running |
| DNS / payments / customer data | unchanged |
| E66 code | on disk and committed; gateway not restarted |

## Release candidate checklist

| Item | Status |
|---|---|
| Tests pass | yes (E66 + E63–E65 + E62/E61/causal) |
| Evidence bundle v3 verifies | yes (demo) |
| Migration plan | `MIGRATION_AND_ROLLBACK.md` |
| Backup verified | E64 backup/restore tests |
| Rollback commit known | previous HEAD `23544989` |
| ClawX API default off | yes |
| Identity gate default for production missions | yes structurally; real issuer PARTIAL |
| Real provider | BLOCKED |
| Off-host anchor | BLOCKED |
| Independent security audit | none |

## Required before any deployment

1. Owner authorization for the specific change window.
2. Backup of `platform-gateway`, `clawx-site`, stores and Traefik config, with restore test.
3. Set ClawX tokens only over a secure channel; never in the repo.
4. Enable the E62 gate with a real issuer registry for production missions.
5. Run the E62 alternate-client suite against the deployed profile.
6. Verify `/missions` and `/api/missions` with a tenant that has no sensitive data.
7. Rollback: restore the previous commit and restart both gateway instances; drop the ClawX route if needed.

## Deployment is not a 200 check

A successful HTTP 200 is not release-quality verification. Required: authenticated read, tenant isolation,
evidence verification, gate refusal test, and an operator sign-off.
