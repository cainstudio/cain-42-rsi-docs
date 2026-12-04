# Research to implementation

| concept | implemented as | evidence |
|---|---|---|
| runtime-assurance split (complex controller vs simple verified monitor) | agent+CAIN propose; independent safety controller can always stop | `cain_outage_safety_still_stops`, `cain_deny_and_gateway_down_cannot_block_estop` |
| commit-time authorization | gateway re-checks permit, world digest, clearance immediately before dispatch | `stale_world_state`, `expired_permit` |
| sensor provenance ≠ truth | signed plant state verified; class/unit/freshness checks; SIMULATED refused in production mode | `sensor_spoofing`, `sensor_replay`, `measurement_validation` |
| protective separation distance (cobot practice) | 0.5 m protective stop; 1.0 m CAIN safe-state threshold | `human_enters_during_motion`, `human_approaching` |
Control barrier functions / reachability: NOT implemented (envelope checks are sampled, not formal).
