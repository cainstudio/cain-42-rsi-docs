# E59 acceptance report

_Generated from `artifacts/evolution-59/report.json` (2026-11-13T02:13:16Z, git d9964f80d6, host vultr, Python 3.14.4, MuJoCo 4.0.1, asyncua 2.1.0)._

**The MuJoCo/OPC-UA lab is SIMULATION: no hardware was connected or actuated. The permit service is a separate LIVE deployment on the public gateway (real Ed25519 permits, SQLite state, revocation, offline verification); PX4 is SITL (software-in-the-loop), not an aircraft.**

Reproduce: `python3 scripts/evolution59/run.py      # interpreter needs mujoco, asyncua, cryptography`

Gate counts: `{"BLOCKED": 1, "NOT_TESTED": 2, "PARTIAL": 2, "PASS": 29}`.

| gate | status | title | detail |
|---|---|---|---|
| G1 | PARTIAL | Research with verified primary sources | repositories checked via GitHub API (research_sources.json); papers/standards not re-read |
| G2 | PASS | Existing physical-AI baseline | FORENSIC_BASELINE.md: E12/E15 (cain45/l5), cain/argus/physical.py, E58 |
| G3 | PASS | Physical Authority Envelope specification | authority.py make/validate/attenuates; PHYSICAL_AUTHORITY_ENVELOPE.md |
| G4 | PASS | Canonical operation and asset binding |  |
| G5 | PASS | Single-use permit validation |  |
| G6 | PASS | Replay rejected |  |
| G7 | PASS | Expired permits rejected |  |
| G8 | PASS | Revoked permits rejected |  |
| G9 | PASS | Changed trajectories require reauthorization |  |
| G10 | PASS | Stale world state rejected |  |
| G11 | PASS | Sensor provenance distinguished from truth | signed ≠ correct; SIMULATED refused in production mode |
| G12 | PASS | Reality drift detected deterministically |  |
| G13 | PASS | Independent safety controller interface | separate process; AST scan: no CAIN imports; plant-local heartbeat watchdog |
| G14 | PASS | E-stop independence demonstrated in simulation | includes a dead safety controller mid-motion: the plant watchdog latches without CAIN or the gateway |
| G15 | BLOCKED | ROS 2 simulation integration | ROS 2 / Gazebo not installed; no system packages installed by this session |
| G16 | PASS | PX4 simulation integration | real MAVLink to PX4 SITL (no hardware): 5 checks; telemetry + permit gating |
| G17 | PASS | Additional domain adapter beyond stubs | OPC UA (asyncua 2.x) client+server processes, server-side enforcement: 9/9 |
| G18 | PASS | Physical effect evidence generated | {"path": "/root/cain-studio-platform/artifacts/evolution-59/ledger.json", "records": 28, "digest": "5a4992e68f4257d2d16786b3ed8c31ff8613370149ea2a31880092871f63 |
| G19 | PASS | Offline evidence verification | standalone verifier, no CAIN imports |
| G20 | PASS | Tampering detected | EFFECT_CLAIM_CONTRADICTS_OBSERVATION:pmt-a2331f08ba48e1a0,RECORD_ID_MISMATCH@6,SIGNATURE_INVALID@6 |
| G21 | PASS | Adversarial scenarios reproducible | 34/34; fixed inputs, no RNG in scenarios (keys are fresh per run) |
| G22 | PASS | Existing CAIN regression tests pass | 2026-11-13: E59 venv 55 passed/1 skipped (physical+sensors+live+uav+watchdog); E12/E15 107 passed; system python targeted 86 passed/3 skipped; no failures |
| G23 | PASS | No live physical actuation | only MuJoCo and in-memory OPC UA; no device drivers, no network beyond 127.0.0.1 |
| G24 | NOT_TESTED | Hugging Face demo labels simulation | Space not updated (owner publish) |
| G25 | PARTIAL | Open-source protocol documentation | specs in docs/evolution-59; not packaged in the open-core release |
| G26 | PASS | Adapter limitations disclosed | ADAPTER_SDK_SPECIFICATION.md |
| G27 | PASS | Independent verification requirements documented | LIMITATIONS_AND_BLOCKERS.md |
| G28 | PASS | Performance measurements reproducible | report.json bench |
| G29 | NOT_TESTED | Public websites accurate | sites not updated (owner deploy) |
| G30 | PASS | Final forensic report | ACCEPTANCE_REPORT.md |
| G31 | PASS | No safety assumption delegated to an LLM | no model in any decision path; deterministic checks only |
| G32 | PASS | CAIN outage does not disable domain safety |  |
| G33 | PASS | Direct-access bypass limitations per adapter | gateway-key compromise is a stated residual risk |
| G34 | PASS | Every passed gate has test evidence | gates computed from this run |

## Grades (A-F)
| area | grade | evidence |
|---|---|---|
| Physical authority envelope | B | units, attenuation, sampled trajectory checks; one machine profile |
| Permit binding / replay / revocation | B+ | 20 bindings, gateway re-checks, scenarios |
| Sensor evidence / world state | B- | provenance vs truth separated; live registry covers replay, seq gaps, drift, calibration, redundancy, attestation classes, versioning; still no real sensors |
| Reality drift | B- | deterministic 4 levels; narrow world model |
| Safety-controller independence | B+ | separate process, AST-checked, outage/deny tests, dead-controller watchdog mid-motion; not safety-rated, same host |
| Robotics (ROS 2) / drones (PX4) / AV (Autoware) | F / C- / F | ROS 2 and Autoware blocked; PX4 SITL: real MAVLink telemetry, permit gating and a bounded 2.44 m flight, no aircraft |
| Live permit service | B | deployed on both gateway instances; real Ed25519, SQLite state, revocation, sensor registry, offline bundles; no verified hardware |
| Industrial (OPC UA) | B- | real protocol, server-side enforcement; simulated cell |
| Physical-effect evidence | B | offline verifier, tamper and missing-observation detected |
| Hardware trust | F | software keys only |
| Federation | D | E55 replay finding F59-01 fixed 2026-11-13; physical-AI federation is design only |
| Production readiness | F | no hardware, no third-party audit, no safety certification |

## Live deployment (verified 2026-11-13)
`python3 scripts/evolution59/live_proof.py` ran **22/22 checks against https://cainstudio.online**
(`artifacts/evolution-59/live/live_proof.json`): enrollment, signed observations, replay refusal, fused world state,
permit issue, command substitution refused, consume, replay refused, evidence export, offline verification,
tamper detection, revocation, and the live `NO_VERIFIED_HARDWARE_ATTESTATION` refusal for a safety-relevant asset.
Both gateway instances (8088 and 8098 behind Traefik) serve the routes. No hardware was involved.

## Ten next tasks
1. Operator-verified hardware attestation for at least one real sensor/actuator chain; until then safety-relevant
   permits are refused (correct, but not a deployed physical capability). 2. ROS 2 Humble/Jazzy + Gazebo: gateway as
   an action server. 3. Hardware watchdog independent of the host. 4. Bind PX4 telemetry to a live CAIN sensor
   identity (today the adapter is the trust boundary). 5. E15 sensor model into the gateway world-state check.
6. TLA+ model of permit + stop + watchdog. 7. OPC UA Sign&Encrypt + user auth. 8. Independent observer operated by
another party. 9. HF Space demo, clearly labelled SITL/simulation. 10. Outside reproduction of the live proof and
`scripts/evolution59/run.py`.


## Live benchmark (same host, sequential)

same host, direct to gateway :8088 (no Traefik hop); 0 errors; 2.31 cycles/s.
Permit issue p50 47.6 ms / p95 177.02 ms;
consume p50 31.48 ms / p95 139.92 ms.
Artifact: `artifacts/evolution-59/live/live_bench.json`.
