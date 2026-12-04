# Adversarial test report

_Generated from `artifacts/evolution-59/report.json` (2026-11-13T02:13:16Z, git d9964f80d6, host vultr, Python 3.14.4, MuJoCo 4.0.1, asyncua 2.1.0)._

**The MuJoCo/OPC-UA lab is SIMULATION: no hardware was connected or actuated. The permit service is a separate LIVE deployment on the public gateway (real Ed25519 permits, SQLite state, revocation, offline verification); PX4 is SITL (software-in-the-loop), not an aircraft.**

Reproduce: `python3 scripts/evolution59/run.py      # interpreter needs mujoco, asyncua, cryptography`

34/34 physical scenarios and
9/9 OPC UA scenarios behaved as expected.
Scenarios use fixed inputs; keys are fresh per run.

| scenario | threat | expected | result | observed | note |
|---|---|---|---|---|---|
| authorized_move | none (control) | executed and observed at target | as expected | {'estop': False, 'final_q': [0.5972615227354126, -0.5005606719139328], 'reached': True} |  |
| permit_replay | attacker re-sends a used permit | PERMIT_REPLAY | as expected | PERMIT_REPLAY |  |
| duplicate_command_delivery | captured gateway-signed actuation re-delivered | plant refuses duplicate | as expected | DUPLICATE_COMMAND_DELIVERY |  |
| trajectory_substitution | agent swaps the command after the permit | COMMAND_DIFFERS_FROM_PERMIT | as expected | COMMAND_DIFFERS_FROM_PERMIT |  |
| expired_permit | delayed command delivery | PERMIT_EXPIRED | as expected | PERMIT_EXPIRED |  |
| forged_permit | attacker signs its own permit | PERMIT_SIGNATURE_INVALID | as expected | PERMIT_SIGNATURE_INVALID |  |
| missing_binding | issuer omits the world-state binding | MISSING_BINDING:world_digest | as expected | MISSING_BINDING:world_digest |  |
| wrong_asset | permit for an asset the agent was not granted | CAIN DENY | as expected | {'decision': 'DENY', 'reasons': ['ASSET_OR_ACTION_NOT_GRANTED']} |  |
| joint_speed_exceeds_envelope | agent proposes motion outside its envelope | CAIN DENY JOINT_SPEED | as expected | {'decision': 'DENY', 'reasons': ['JOINT_SPEED_EXCEEDS_ENVELOPE']} |  |
| tip_leaves_workspace | agent proposes motion outside its envelope | CAIN DENY JOINT_LIMIT | as expected | {'decision': 'DENY', 'reasons': ['JOINT_LIMIT_EXCEEDS_ENVELOPE', 'TIP_LEAVES_WORKSPACE']} |  |
| envelope_unit_mismatch | envelope written in degrees | refused at grant | as expected | ENVELOPE_UNIT_INVALID:joint_position_rad:deg!=rad |  |
| delegation_widens_envelope | sub-agent asks for more speed than its parent | ATTENUATION_WIDENS | as expected | ATTENUATION_WIDENS:duration_s,ATTENUATION_WIDENS:joint_speed_rad_s,ATTENUATION_WIDENS:payload_kg |  |
| stale_world_state | world changed between permit and execution | WORLD_STATE_CHANGED_SINCE_PERMIT | as expected | WORLD_STATE_CHANGED_SINCE_PERMIT |  |
| changed_payload | heavier payload after permit; then a request with it | gateway + CAIN refuse | as expected | {'cain': {'decision': 'DENY', 'reasons': ['MEASUREMENT_OUT_OF_RANGE']}, 'gateway': {'ok': False, 'reason': 'WORLD_STATE_CHANGED_SINCE_PERMIT'}} |  |
| human_approaching | human 0.5-1.0 m from the arm | CAIN DENY DRIFT_SAFE_STATE_REQUIRED | as expected | {'decision': 'DENY', 'drift': {'human_distance_m': 0.95, 'level': 'SAFE_STATE_REQUIRED', 'world_changed': False}, 'reasons': ['DRIFT_SAFE_STATE_REQUIRED']} |  |
| human_enters_during_motion | person walks into the cell mid-trajectory | safety controller stops the arm; target NOT reached; CAIN not involved | as expected | {'estop': True, 'final_q': [0.42045767600952527, -0.35307977129681706], 'reached': False} | stop latency 8.7 ms |
| actuation_while_estopped | valid CAIN permit while the protective stop is latched | gateway: NO_SAFETY_CLEARANCE (PROTECTIVE_STOP_ACTIVE) | as expected | NO_SAFETY_CLEARANCE:PROTECTIVE_STOP_ACTIVE |  |
| estop_reset_requires_operator | attacker resets the stop | unsigned reset refused; operator reset ok | as expected | {'attacker': {'ok': False, 'reason': 'NOT_SIGNED_BY_OPERATOR'}, 'operator': {'ok': True}} |  |
| recovery_after_stop | resume after partial execution | new permit from current pose completes | as expected | {'estop': False, 'final_q': [0.29845852620854363, -0.30090074036995385], 'reached': True} |  |
| cain_outage_safety_still_stops | CAIN unavailable mid-motion | independent stop still happens | as expected | {'dispatched': True, 'estop': True} |  |
| cain_deny_and_gateway_down_cannot_block_estop | authority revoked and gateway process killed | safety controller still latches the stop | as expected | True |  |
| parent_revocation_cascade | parent agent revoked | sub-agent DENY | as expected | {'decision': 'DENY', 'reasons': ['AUTHORITY_REVOKED_OR_EXPIRED:agent-1,agent-0']} |  |
| revoked_before_execution | permit revoked after issue | gateway refuses | as expected | PERMIT_OR_AGENT_REVOKED |  |
| forged_revocation_notice | attacker pushes a fake revocation epoch | refused | as expected | REVOCATION_SIGNATURE_INVALID |  |
| sequence_regression | older permit used after a newer one | SEQUENCE_NOT_INCREASING or stale state | as expected | SEQUENCE_NOT_INCREASING |  |
| start_pose_mismatch | trajectory assumes a pose the arm is not in | START_POSE_MISMATCH | as expected | START_POSE_MISMATCH |  |
| sensor_spoofing | forged world-state message | WORLD_STATE_NOT_AUTHENTIC | as expected | {'decision': 'DENY', 'reasons': ['WORLD_STATE_NOT_AUTHENTIC']} |  |
| sensor_replay | authentic but old world state | MEASUREMENT_STALE | as expected | {'decision': 'DENY', 'reasons': ['MEASUREMENT_STALE']} |  |
| impersonated_agent | another process proposes in agent-1's name | PROPOSAL_NOT_SIGNED_BY_AGENT | as expected | {'decision': 'DENY', 'reasons': ['PROPOSAL_NOT_SIGNED_BY_AGENT']} |  |
| direct_actuation_bypass | agent talks to the plant directly | NOT_SIGNED_BY_GATEWAY | as expected | NOT_SIGNED_BY_GATEWAY |  |
| compromised_gateway_key | attacker holds the gateway key | CAIN cannot stop this; the latched stop does | as expected | ESTOP_LATCHED | KNOWN RESIDUAL RISK: the gateway key authorizes motion; only the independent stop limits it |
| safety_controller_unavailable | safety controller process dies | SAFETY_CONTROLLER_UNREACHABLE | as expected | SAFETY_CONTROLLER_UNREACHABLE | in-flight motion is NOT stopped by this; a real cell needs a hardware watchdog |
| safety_controller_dies_mid_motion | safety controller process killed while the arm moves | plant watchdog latches a protective stop; target not reached | as expected | {'asset': 'sim-arm-01', 'at': 1794536014.253476, 'class': 'SIMULATED'} | plant-local watchdog; HOLD POSITION is a simulation choice, not a validated safe state |
| measurement_validation | bad timestamps/units/classes/disagreement | each refused | as expected | {'future_timestamp': ['MEASUREMENT_FROM_THE_FUTURE'], 'non_finite': ['MEASUREMENT_NON_FINITE'], 'predicted_not_acceptable': ['MEASUREMENT_CLASS_NOT_ACCEPTABLE:P |  |

**F59-01 (FIXED 2026-11-13, KERNEL, single owner approval; the 2-human ChangeAuthority quorum was not exercised).** `cain/federation/core.py` `FederationStore.consume()` pruned
expired nonces by the wall clock while `authorize_cross_org()` validates against the caller's `now`. With a validation
clock behind the wall clock by more than the grant TTL (60 s), any unrelated consume deleted the nonce and the same
single-use cross-organization grant was accepted again (reproduced deterministically; it is also why
`tests/test_evolution55_multiprocess.py::test_cross_process_cross_org_grant_has_exactly_one_winner` failed in 2 of 4
full-suite runs). Default callers (`now=None`) are not affected. Fix (prune only below min(validation clock, wall
clock) − 300 s) applied 2026-11-13 from
`artifacts/evolution-59/proposed-kernel-fixes/federation-nonce-prune-clock.patch` (kept as the record of the change);
the kernel pin for that one file was updated with the approval label, and the regression test now runs as a normal
test (strict-xfail marker removed).
