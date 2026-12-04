# Research landscape (E59)

Repositories from the E59 brief, checked 2026-11-12T19:41:14Z (unauthenticated GitHub REST API; metadata only, no code executed):

| repo | http | license | pushed_at | latest_release | archived | description |
|---|---|---|---|---|---|---|
| NVIDIA/OpenShell | 200 | Apache-2.0 | 2026-11-12T19:05:25Z | v0.1.8 | False | OpenShell is the safe, private runtime for autonomous AI agents. |
| autowarefoundation/autoware | 200 | Apache-2.0 | 2026-11-12T14:11:10Z | 2.1.0 | False | Autoware - the world's leading open-source software project for autonomous driving |
| PX4/PX4-Autopilot | 200 | BSD-3-Clause | 2026-11-12T18:57:19Z | v1.17.0 | False | PX4 Autopilot Software |
| ArduPilot/ardupilot | 200 | GPL-3.0 | 2026-11-12T17:06:59Z | Plane-4.7.2 | False | ArduPlane, ArduCopter, ArduRover, ArduSub source |
| ros2/ros2 | 200 | None | 2026-11-04T14:02:39Z | release-lyrical-20260807 | False | The Robot Operating System, is a meta operating system for robots. |
| ros-controls/ros2_control | 200 | Apache-2.0 | 2026-11-11T14:46:36Z | None | False | Generic and simple controls framework for ROS 2 |
| moveit/moveit2 | 200 | BSD-3-Clause | 2026-10-28T19:03:40Z | None | False | :robot: MoveIt for ROS 2 |
| ros-industrial/ros_industrial | 404 |  |  |  |  |  |
| open62541/open62541 | 200 | MPL-2.0 | 2026-11-12T15:53:26Z | v1.5.10 | False | Open source implementation of OPC UA (OPC Unified Architecture) aka IEC 62541 licensed under Mozilla Public License v2.0 |
| cedar-policy/cedar | 200 | Apache-2.0 | 2026-11-12T18:14:39Z | cedar-policy-cli-v4.14.1 | False | Implementation of the Cedar Policy Language |
| open-policy-agent/opa | 200 | Apache-2.0 | 2026-11-12T18:22:35Z | v1.22.4 | False | Open Policy Agent (OPA) is an open source, general-purpose policy engine. |
| spiffe/spire | 200 | Apache-2.0 | 2026-11-12T14:48:27Z | v1.16.0 | False | The SPIFFE Runtime Environment |
| sigstore/cosign | 200 | Apache-2.0 | 2026-11-12T19:00:30Z | v3.1.4 | False | Code signing and transparency for containers and binaries |
| in-toto/in-toto | 200 | NOASSERTION | 2026-08-27T21:33:28Z | v3.1.0 | False | in-toto is a framework to protect supply chain integrity. |
| google-deepmind/mujoco | 200 | Apache-2.0 | 2026-11-12T14:11:02Z | 4.0.1 | False | Multi-Joint dynamics with Contact. A general purpose physics simulator. |
| FreeOpcUa/opcua-asyncio | 200 | LGPL-3.0 | 2026-11-11T07:50:16Z | v2.1.0 | False | OPC UA library for python >= 3.10 |
| ArduPilot/pymavlink | 200 | NOASSERTION | 2026-11-11T09:35:56Z | v2.4.50 | False | python MAVLink interface and utilities |

- `ros-industrial/ros_industrial` returns **404**: that URL from the brief does not exist; not cited further.
- Licences matter for reuse: ArduPilot is GPL-3.0; asyncua (used here as a dependency) is LGPL-3.0; in-toto and
  pymavlink report NOASSERTION. No code from any of these was copied.
- Papers and standards (ISO 10218-1/-2:2025, ISO 13849-1, IEC 61508, ISO 26262, ISO 21448, ISO 3691-4, runtime
  assurance / control-barrier-function literature) were **not** re-read in this run; nothing here claims compliance
  with any of them.
