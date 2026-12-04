# Physical AI governance (SIMULATED)

`distributed.physical_sim`: a mission authority (geofence polygon, max speed, time window, abort) checked before every simulated move of a simulated robot; an operator abort at step 250; an independent simulated E-stop at step 320 that CAIN cannot clear. 400 random commands, seed 57.

What it shows: in simulation no command outside the geofence or above the speed limit was executed and no move happened after abort. What it does not show: anything about real robots, vehicles, PLCs, timing, sensor error or safety certification. No hardware was controlled. CAIN never replaces an emergency stop or a certified safety system; mission authority would sit in front of an existing safety controller, not in place of it.
