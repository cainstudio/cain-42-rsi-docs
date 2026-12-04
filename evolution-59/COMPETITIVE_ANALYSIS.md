# Competitive analysis

Metadata and documentation only; no competitor was run here, so no superiority claim is made.

| project | role | relation to CAIN |
|---|---|---|
| NVIDIA OpenShell | agent sandboxing / runtime enforcement | complementary: isolates the agent process; CAIN governs the authority of the action it proposes |
| PX4 / ArduPilot | flight control + native failsafes | CAIN must sit above, never replace, geofence/failsafe/RTL |
| Autoware | AV stack (planning → control) | CAIN could bound mission/route/speed envelopes; real-time vehicle safety stays in the stack |
| ROS 2 / ros2_control / MoveIt 2 | robot middleware / control / planning | natural integration point: an action-server boundary like `gateway.py`; not built (ROS 2 not installed) |
| open62541 / asyncua | OPC UA stacks | E59 uses asyncua; enforcement placed in the server's method, not the client |
| Cedar / OPA | policy decisions | could replace CAIN's hand-written envelope checks as the decision language; not integrated |
CAIN's difference in E59: authority checks re-done at a device-side boundary with fresh world state and a fresh
clearance from an independent safety controller. Weaker: no real robot stack integration, no hardware trust.
