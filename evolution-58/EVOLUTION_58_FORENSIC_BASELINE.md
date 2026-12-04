# E58 forensic baseline

_Generated from `artifacts/evolution-58/report.json` (2026-11-12T18:49:44Z, git 2ed3038756, host vultr, Python 3.14.4, Terraform v1.16.4, git version 2.53.0, postgres:16-alpine (disposable, tmpfs))._

Reproduce: `python3 scripts/evolution58/run.py --start-pg   # interpreter needs psycopg 3 + cryptography; docker, terraform, git`

## State found when this session took over (2026-11-12 18:16 UTC)
An earlier session had left uncommitted E58 work, idle for ~4 h: `cain/execution_fabric/` (`fabric.py`, `pg.py`,
`setup_pg.py`, `adapters.py`, `observer.py`, `lab.py`) and a `mode="prepare"` branch in
`cain/causal_authority/engine.py`. No docs, no tests, no report. Its lab hung on first run (see below).

## Previous evolutions, re-run
- E47-E57 suites re-run: see G24. E56's three KERNEL findings and E57's single-use race were fixed earlier the same
  day (commit `2ecc240cf`), with E56 G6/G7 kept honest by a historical replay (`cain/assurance/e56/replay.py`).
- Prior claims taken from documents were not trusted; each E58 gate below is computed from this run.

## Defects found in the inherited E58 code (all fixed and re-tested)
| defect | effect | fix |
|---|---|---|
| lab `concurrent_replay_same_token` deadlocked | the whole lab hung until killed | barrier timeout; PostgreSQL serializes the two inserts on the unique index, which is reported |
| read-only observer role lacked `USAGE` on schema `cain` | independent observation impossible | grant |
| observation taken at the end of the run, after the row was deleted | observer would report a mismatch | observe immediately after the effect |
| `setup_pg.setup` not re-runnable | second run failed on its own no-truncate trigger | drop that trigger before reset |
| **an approved action could be prepared repeatedly** | each re-authorization minted a fresh commit authorization; only the protected system's own checks (e.g. terraform's stale-plan refusal) stopped a second effect | `prepared_actions` table: one prepare per action node, checked inside the consuming transaction |
| `commit(mode=...)` accepted any value as `effect` | silent mis-routing | unknown mode raises |

## Where authorization is checked vs enforced
| path | checked | enforced | still valid at commit? |
|---|---|---|---|
| PostgreSQL | E57 engine (authorize + prepare) | row trigger + deferred commit trigger in the database | yes: re-checked AT COMMIT under a row lock |
| Git | E57 engine + adapter re-check | `pre-receive` hook in the protected repository | yes: hook checks token/revocation/expiry at push |
| Terraform | E57 engine + adapter re-check | adapter process (+ terraform stale-plan check) | re-checked immediately before apply; no hook inside terraform |
