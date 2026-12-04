# PX4 / drone governance — SITL integrated, hardware BLOCKED

A real PX4 SITL container (`cain59-px4-sitl`) is running on this host. `cain/physical_fabric/uav.py` speaks MAVLink
(`pymavlink`) to it and was executed three ways:

1. heartbeat + telemetry (GPS fix 3, battery, mode, relative altitude) — `artifacts/evolution-59/px4/sitl_telemetry.json`;
2. permit gate: a CAIN-signed mission inside the envelope is accepted; an out-of-geofence mission and a substituted
   command are refused **before any MAVLink command is sent**;
3. bounded flight: PX4 SITL armed, entered TAKEOFF, climbed to **2.44 m** and landed; success required observed
   altitude and a landing, not just a sent command (`artifacts/evolution-59/px4/sitl_flight.json`).

Envelope: geofence radius, altitude min/max, speed, duration, battery floor, max waypoints, telemetry freshness, GPS
fix, current position. Failsafes, geofence, RTL and operator override in PX4 are untouched. The adapter reaches SITL
through the container network namespace (`nsenter`); this is a lab path, not a deployment pattern.

**Hardware is BLOCKED:** no aircraft, airframe, propulsion, airspace authority or certified flight controller. SITL
results are simulation results and are not a safety certification. ArduPilot was not tested.
