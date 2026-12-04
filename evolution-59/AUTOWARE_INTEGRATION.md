# Autoware integration — architecture only

Not run. CAIN could authorize bounded missions (route, operating area, speed envelope, operating mode) before the
planner runs, and require reauthorization on mode changes. Braking, steering, collision avoidance and minimal-risk
manoeuvres remain Autoware's / the vehicle's. Starting point: recorded-data replay, then simulation.
