# E95 — long-horizon mission and recovery

7 stages, 31.22 s, 1 interruption(s), 1 promotion, journal chain True, registry chain True.

The mission used a seven-stage journal (`observe`, `candidates`, `dev`, `select`, `heldout`,
`promote`, `evidence`). A real process exit (`os._exit(17)`) was injected after a stage; a new process
resumed from the journal, reused completed stages, and completed with exactly one promotion. The
journal and registry hash chains both verify.

## Exact duration

See `artifacts/e95/mission/mission_summary.json`. This is a minutes-scale mission, not a 6/24/72-hour
run. No multi-day mission was attempted; that gate is BLOCKED.

## Interruption

The recorded interruption is a process exit, not a host reboot or provider outage. Worker replacement,
stale claims and provider outages are BLOCKED / not exercised in E95.
