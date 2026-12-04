# Physical Authority Envelope (`cain59.envelope.v1`)

Fields (units are part of the schema and must match exactly; a wrong unit is refused, never converted):
`joint_position_rad {min[], max[]}`, `joint_speed_rad_s {max}`, `workspace_xy_m {x[], y[]}`, `duration_s {max}`,
`payload_kg {max}`, `human_separation_m {min}`, `start_pose_tolerance_rad {max}`, plus `asset`, `action`.
Validation (`authority.validate_envelope`): missing field, wrong unit, non-finite, contradictory bounds, non-positive
limits → refused. Delegation (`authority.attenuates`): every child bound must lie inside the parent's (monotonic);
asset/action may not change. Trajectory check (`gateway.check_trajectory`, used by CAIN and re-run by the gateway):
monotonic time, duration, joint limits and joint speed on 11 samples per segment, tip inside the workspace via the
gateway's own forward kinematics. Sampled, not a formal reachability proof. The profile is specific to a 2-link
planar arm; other machines need their own profile — one universal numeric policy is not claimed.
