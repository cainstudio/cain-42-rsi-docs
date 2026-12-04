# Independent safety controller

`cain/physical_fabric/safety.py`. Separate OS process started with `python -I`; imports (AST-checked):
["__future__", "json", "math", "pathlib", "sys", "threading", "time", "wire"]. It reads the plant directly,
verifies the plant signature, latches the plant's stop when a person is within 0.5 m (or plant state cannot be read
for 3 poll periods), grants 0.5 s clearances, and resets only on a signed operator request after the person stayed
clear ≥ 0.5 s. CAIN has no code path to it. A CAIN permit is not a safety certification; a CAIN DENY cannot prevent a
stop (`cain_deny_and_gateway_down_cannot_block_estop`). Stop latency: {"max_ms": 27.236, "mean_ms": 17.561, "n": 10, "note": "safety controller polls at 50 Hz; wall-clock stamps in one host; SIMULATED", "p50_ms": 19.634, "p95_ms": 27.236, "p99_ms": 27.236}.
If the safety controller process dies mid-motion, the plant's local heartbeat watchdog latches HOLD
(`safety_controller_dies_mid_motion`); HOLD is this simulation's safe state, not a validated one. The watchdog is
software on the same host — a real cell needs an independent hardware watchdog.
