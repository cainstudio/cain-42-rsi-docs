# E59 forensic baseline

_Generated from `artifacts/evolution-59/report.json` (2026-11-13T02:13:16Z, git d9964f80d6, host vultr, Python 3.14.4, MuJoCo 4.0.1, asyncua 2.1.0)._

**The MuJoCo/OPC-UA lab is SIMULATION: no hardware was connected or actuated. The permit service is a separate LIVE deployment on the public gateway (real Ed25519 permits, SQLite state, revocation, offline verification); PX4 is SITL (software-in-the-loop), not an aircraft.**

Reproduce: `python3 scripts/evolution59/run.py      # interpreter needs mujoco, asyncua, cryptography`

| capability | source | implementation | test | deployment | limitation |
|---|---|---|---|---|---|
| E12 perception / sensor evidence | `cain45/l5/perception.py` | IMPLEMENTED_AND_TESTED | `tests/test_cain42_e12_*` | none hosted | software sensors only |
| E15 spatial/physical governance (world state, drift, trajectory, safe state) | `cain45/l5/spatial_physical.py` (5.4k lines) | IMPLEMENTED_AND_TESTED in-process | `tests/test_cain42_e15_*` | none hosted | no real sensors/robots/actuators, single process |
| ARGUS physical assurance stage | `cain/argus/physical.py` | SIMULATED | ARGUS suite | hosted stage (restriction-only) | no hardware |
| E58 execution fabric / commit boundary | `cain/execution_fabric/` | IMPLEMENTED_AND_TESTED | `tests/test_evolution58_fabric.py` | not deployed | DB/Git/Terraform only |
| **E59 physical authority fabric** | `cain/physical_fabric/` | IMPLEMENTED_AND_TESTED, SIMULATED | `tests/test_evolution59_physical.py` | not deployed | this document |

The publicly disclosed E15 limitations (no real camera/LiDAR/radar/GNSS, vehicle, robot or actuator; software keys;
unverified multi-host; no independent reproduction; no real-world adversarial validation; hosted E15 not
implemented) **all still hold**. E59 adds a multi-process simulation with a real physics engine and a real
industrial protocol stack; it does not remove any of those limitations.

Regression during this run: PASS — 2026-11-13: E59 venv 55 passed/1 skipped (physical+sensors+live+uav+watchdog); E12/E15 107 passed; system python targeted 86 passed/3 skipped; no failures
