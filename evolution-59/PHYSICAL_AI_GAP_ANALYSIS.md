# Physical AI gap analysis

| gap (from E15) | E59 | still open |
|---|---|---|
| single process | plant, gateway, safety controller, OPC UA cell are separate OS processes | one host |
| no execution boundary on the device side | `gateway.py` holds the only actuation key; re-checks every binding | gateway key compromise = motion without permit (scenario `compromised_gateway_key`) |
| no safety controller separation | `safety.py`: own key, own plant reads, owns the latched stop; no CAIN imports (AST-checked) | simulated, not safety-rated; no hardware watchdog |
| no real simulator | MuJoCo 4.0.1 2-link arm at 500 Hz | no ROS 2 / Gazebo / Isaac / Autoware on this host |
| no live authority service | `cain/physical_fabric/live.py` + `routers/physical_fabric_live.py`, deployed on the gateway with persistent state | no hardware attestation authority; safety_relevant permits are refused |
| dead safety controller leaves motion running | plant-local heartbeat watchdog latches a protective stop (`watchdog.py`) | HOLD is a simulation safe state; no hardware watchdog |
| no real protocol adapter | OPC UA (asyncua) client+server with server-side enforcement; PX4 SITL over real MAVLink (telemetry + permit gating + bounded flight) | simulated cell/vehicle; SecurityPolicy None on loopback; no aircraft |
| software keys | live service marks attestation `attestation_verified=false`; safety-relevant assets refuse without operator-verified hardware attestation | no TPM/TEE/HSM on this host; no verified sensor exists |
