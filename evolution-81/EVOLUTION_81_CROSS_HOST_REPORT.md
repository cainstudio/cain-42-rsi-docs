# Evolution 81 — Cross-Host Report

## Replica

`root@45.76.169.191` — authorized development replica. Probe: `{'error': '', 'reachable': True, 'replica': 'root@45.76.169.191', 'stdout': ['vultr', '2', 'Python 3.14.4']}`.

## Phase 1 — real second-host execution

- tasks sent: 8
- remote rows: 8
- committed: 8
- value mismatches: 0
- remote host id: `439fc2dcdf5d69fa`

The remote worker is a standalone script importing no CAIN code; it signs its result with a host
key and writes a single effect file keyed by idempotency key.

## Phase 2 — lost acknowledgement recovery

- connection killed: `True`
- leases recovered: 1
- retry status: `DUPLICATE_SUPPRESSED`
- duplicate suppressed: `True`
- effects for the lost task: 1
- no duplicate effect: `True`

## Status and limits

`PASS`. same administrative domain; not an independent witness. This is not a network-partition test, not a
host-failure drill and not an independent witness. Evidence replication to the second host is
recorded in `second_host_verification.json` (`ok=True`).
