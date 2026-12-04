# Safety case and formal assurance (simulation scope)

| hazard | safety goal | control | verification | residual risk |
|---|---|---|---|---|
| arm strikes a person | stop before contact | independent controller, 0.5 m protective stop, latched | `human_enters_during_motion`, e-stop latency bench | sim only; 50 Hz polling; not safety-rated |
| motion outside the agreed space | stay in envelope | CAIN + gateway envelope checks | speed/limit/workspace scenarios | sampled checks, no formal reachability |
| stale or swapped command | execute only what was authorized now | digest binding, single-use nonce, sequence, expiry, world digest | replay/substitution/stale scenarios | gateway key compromise |
| CAIN failure blocks safety | safety independent of CAIN | separate process, no CAIN imports, owns e-stop | outage and gateway-down scenarios | no hardware watchdog for a dead safety controller |
No standard (ISO 10218, ISO 13849, IEC 61508, ISO 26262, ISO 21448, ISO 3691-4) is claimed. No TLA+/Alloy/Z3 model
was written for E59. A dead safety-controller process is covered by a plant-local heartbeat watchdog (tested
mid-motion); it is not a certified safety function.
