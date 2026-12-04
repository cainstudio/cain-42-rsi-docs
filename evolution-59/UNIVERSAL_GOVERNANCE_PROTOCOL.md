# Universal governance protocol (E59 physical profile)

Messages are canonical JSON (sorted keys, no NaN/Inf) signed with Ed25519 under a domain string:
`cain59.proposal` (agent), `cain59.permit` / `cain59.revocation` (CAIN), `cain59.actuate` (gateway),
`cain59.plant.state` / `cain59.plant.ack` (device), `cain59.safety.estop|estop_reset|clearance` (safety controller),
`cain59.operator.reset` (human operator), `cain59.ledger` (evidence). Every role has its own key; a verifier pins keys
per role. Implementation: `cain/physical_fabric/wire.py` (stdlib + cryptography only, ~120 lines) — implementable
without CAIN Studio. Versioning: `cain59.envelope.v1`, `cain59.physical-effect-ledger.v1`.
