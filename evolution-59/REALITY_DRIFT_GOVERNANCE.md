# Reality-drift governance

Deterministic levels (`authority.classify_drift`, no model involved):
| level | condition | response |
|---|---|---|
| HARMLESS | world digest unchanged | proceed |
| REEVALUATE | world changed, human ≥ 2 × separation | new permit needed (gateway refuses the old one: `WORLD_STATE_CHANGED_SINCE_PERMIT`) |
| SAFE_STATE_REQUIRED | human within 2 × separation | CAIN issues no permit |
| INDEPENDENT_SAFETY | human within separation | the safety controller stops the arm; CAIN only records |
Tested: `stale_world_state`, `changed_payload`, `human_approaching`, `human_enters_during_motion`. Not modelled:
terrain, traffic, weather, actuator degradation, localization uncertainty.
