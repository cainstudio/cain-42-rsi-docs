# Architecture — E68

## New modules

| Module | Role |
|---|---|
| `fleet.py` (extended) | `spawn_batch` pre-fork COW workers; `spawn_remote` over SSH; PSS stats |
| `scheduler.py` | host registry, least-loaded placement, in-flight/rate backpressure |
| `endurance.py` | real wall-clock worker fleet run; aggregate worker-hours |
| `evidence_store.py` | durable SQLite index + content-addressed artifacts + bundle index + retention |
| `ssh_anchor.py` | signed head anchoring on a different host over SSH |
| `check68.py` | 36 invariants |
| `lab68.py` | 171 scenarios |
| `scripts/evolution68/remote_worker.py` | self-contained remote worker (no CAIN imports) |
| `clawx-site/server.py` | `/api/public/missions` demo route (default off) |

## Scale path

```
child grants → spawn_batch(n) [fork, COW, batched before threads]
             → register + heartbeat per process
             → scheduler picks least-loaded worker with capability
             → parent authorizes each task
             → worker re-checks grant → allowlisted op → artifact
             → content-addressed evidence store → bundle → offline verifier
```

## Multi-host

`spawn_remote` writes the grant and self-contained worker script to the remote host, launches it over SSH,
and fetches artifacts back. Only the grant (a capability, not a key) and public authority key are transferred.

## Defaults

- No provider configured → router refuses.
- Supervisor off; external authorizer required.
- ClawX authenticated API requires a token; public demo requires an explicit flag.
- Fleet bound mandatory.
- No production deployment.

## Limits

Pre-fork workers are not container-isolated; the remote host is the same operator; evidence anchoring is
different-host but same-domain; endurance is minutes, not thousands of hours.


## Fabric extension topology

```
coordinator (authority, SQLite, missions, providers, AETHER-33)
  -> node agent (host key pinned; no authority)
    -> zygote (pre-loaded fork server; uid/netns/rlimits)
      -> worker process (identity key, credential, grant, ticket)
```

Per operation: mission RUNNING -> grant -> credential -> decision -> short-lived ticket -> worker re-verification ->
signed result -> independent different-field re-execution -> verification record -> v5 evidence bundle -> ClawX
projection. See `FABRIC.md`.
