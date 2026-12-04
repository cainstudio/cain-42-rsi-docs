# Deployment Readiness

**E67 is not deployed and is not authorized for production deployment.**

| Item | Status |
|---|---|
| Production gateway | untouched since 2026-11-13 15:35 UTC |
| Sites | cainstudio.online 200, clawx.click 200 |
| ClawX mission API | 404 (tokens unset) |
| Background daemon | not running |
| DNS/payments/customer data | unchanged |

## Required approvals before deployment

1. Owner authorization for the change window.
2. Security review of the worker protocol and bwrap profile.
3. Real provider credentials and a data-handling decision.
4. E62 issuer registry configured for production missions.
5. ClawX tokens provisioned securely and rotated.
6. Backup of gateway, site, stores and Traefik config, with a tested restore.
7. A 1-hour actual soak, then staged 24/72/168-hour runs.
8. Rollback rehearsal to `9e8aa839`.

## Deployment plan (when approved)

1. Tag and freeze the release commit.
2. Back up `/root/cain-studio-platform`, `/etc/traefik/dynamic`, systemd units and stores.
3. Deploy code (no schema migration required).
4. Set ClawX tokens in the service environment, restart the site only.
5. Verify `/missions` read with a non-sensitive tenant, ingestion, 401/404 behaviour.
6. Verify a production-profile mission refuses without the gate; enable the gate only with a real registry.
7. Monitor for 24 h; keep the previous commit ready.

A 200 response is not release verification.
