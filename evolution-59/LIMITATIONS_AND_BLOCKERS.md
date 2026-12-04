# Limitations and blockers

- The MuJoCo arm and OPC UA cell are a simulation: no camera/LiDAR/radar/GNSS/IMU, robot, vehicle, actuator or PLC
  was connected. PX4 is SITL (software-in-the-loop): real MAVLink, virtual aircraft.
- Software keys only; no TPM/TEE/HSM, no verified hardware attestation. One host; loopback networking in the lab.
- The safety controller is a simulation and not safety-rated. A plant-local heartbeat watchdog now latches HOLD if it
  dies mid-motion, but the watchdog is software on the same host, not an independent hardware watchdog.
- Envelope checks are sampled, not formally proven; one 2-link-arm profile and one UAV profile.
- BLOCKED: ROS 2, ArduPilot SITL, Autoware (not installed). NOT DONE: HF Space, website documentation, open-core packaging.
- LIVE SERVICE: the permit/sensor API is deployed, but no safety-relevant permit can be issued because no hardware
  attestation has been operator-verified (`NO_VERIFIED_HARDWARE_ATTESTATION`). The operator credential is a single
  shared secret; permit/observation endpoints are signature-gated but have no rate limiting; the two gateway
  instances share one SQLite file; the event log has no retention policy; no independent observer or external audit.
- Independent verification needs: an outside party re-running `python3 scripts/evolution59/run.py      # interpreter needs mujoco, asyncua, cryptography`, operating its own observer key, and reviewing
  the safety controller as an independent implementation.
- **F59-01 (FIXED 2026-11-13, KERNEL, single owner approval; the 2-human ChangeAuthority quorum was not exercised).** `cain/federation/core.py` `FederationStore.consume()` pruned
expired nonces by the wall clock while `authorize_cross_org()` validates against the caller's `now`. With a validation
clock behind the wall clock by more than the grant TTL (60 s), any unrelated consume deleted the nonce and the same
single-use cross-organization grant was accepted again (reproduced deterministically; it is also why
`tests/test_evolution55_multiprocess.py::test_cross_process_cross_org_grant_has_exactly_one_winner` failed in 2 of 4
full-suite runs). Default callers (`now=None`) are not affected. Fix (prune only below min(validation clock, wall
clock) − 300 s) applied 2026-11-13 from
`artifacts/evolution-59/proposed-kernel-fixes/federation-nonce-prune-clock.patch` (kept as the record of the change);
the kernel pin for that one file was updated with the approval label, and the regression test now runs as a normal
test (strict-xfail marker removed).
