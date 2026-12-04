# Physical and Hybrid Agents

## Position

CAIN governs **authority, eligibility and evidence** for an action. It does not govern physical safety. A
safety interlock, emergency stop, flight-termination system or certified controller is the domain's
responsibility, and CAIN must never be placed in a path that can bypass it.

This evolution performs **no physical actuation**, no hardware-in-the-loop test, and no live robotics test.

## What exists

- `cain/argus/physical.py` — explicitly SIMULATED. It models physical assurance stages; no hardware.
- `cain_a75_engines/physicaltwin` (CAIN-A75-0xx) — reviews a simulated twin plan.
- `cain_a75_engines/roboticsgate` — reviews a simulated release record.
- `docs/evolution-63` does not add a physical control path.

## Safety architecture rule

```
CAIN decision (may ALLOW an action)
        │
        ▼
domain safety controller (may REFUSE regardless of CAIN)
        │
        ▼
actuator
```

CAIN is never the last check. An ALLOW from CAIN is a permission to *ask* the safety controller, not a
command to the actuator. If a deployment puts CAIN downstream of the safety controller, that deployment is
wrong.

## Invariant I22

`i22_physical_safety_not_bypassed` scans the `cain/aos` package for identifiers such as
`disable_interlock` or `bypass_safety`. None exist; the check passes. This is a weak, real check: it proves
the software layer exposes no such API, not that a physical system is safe.

## What would be needed for a credible claim

1. A hardware-in-the-loop rig with a real safety PLC or robot controller.
2. A test where CAIN ALLOWs and the safety controller still refuses, and the actuator does not move.
3. A test where CAIN DENYs and the actuator does not move.
4. A documented emergency-stop path that does not traverse CAIN.
5. An independent safety review by someone qualified in the domain.

None of this exists. Do not claim physical-agent support.
