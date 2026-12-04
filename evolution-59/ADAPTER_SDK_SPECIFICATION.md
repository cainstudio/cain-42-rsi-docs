# Adapter SDK specification

| adapter | protocol version | operations | enforcement point | level | known bypass |
|---|---|---|---|---|---|
| sim arm (MuJoCo) | cain59 v1 | move_joints | device-side gateway + independent safety controller | 2 (functional, simulation-tested) | anyone holding the gateway key; plant process access |
| OPC UA cell | cain59 v1 | apply_recipe; read-only monitoring | OPC UA server method | 2 | server process/admin access; SecurityPolicy None in the lab |
| ROS 2 / PX4 / Autoware | — | — | — | 0 (not built) | — |
Levels: 0 docs only, 1 protocol-compatible, 2 simulation-tested, 3 HIL-tested, 4 independently assessed. Nothing here
is above level 2; nothing is certified.
