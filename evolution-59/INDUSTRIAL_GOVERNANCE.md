# Industrial governance (OPC UA)

**SIMULATED.** MuJoCo physics, simulated safety controller, simulated OPC UA cell, software device keys. Real OPC UA protocol (asyncua 2.1.0) between separate client and server processes. Enforcement is
**in the server**: `RecipeId` is not writable by clients; the only path is method `ApplyRecipe(permit, recipe)`, which
checks the CAIN permit itself and the cell's own allow-list. Read-only monitoring needs no permit.

| scenario | expected | result | observed |
|---|---|---|---|
| read_only_monitoring | reads need no permit | as expected | {'recipe': 'R-000', 'state': 'IDLE'} |
| direct_variable_write | refused by the OPC UA server (not writable) | as expected | BadUserAccessDenied |
| authorized_recipe_change | APPLIED and observed | as expected | {'recipe': 'R-100', 'result': 'APPLIED'} |
| opcua_permit_replay | REFUSED:PERMIT_REPLAY | as expected | REFUSED:PERMIT_REPLAY |
| opcua_recipe_substitution | REFUSED:RECIPE_DIFFERS_FROM_PERMIT | as expected | REFUSED:RECIPE_DIFFERS_FROM_PERMIT |
| opcua_expired_permit | REFUSED:PERMIT_EXPIRED | as expected | REFUSED:PERMIT_EXPIRED |
| opcua_forged_permit | REFUSED:PERMIT_SIGNATURE_INVALID | as expected | REFUSED:PERMIT_SIGNATURE_INVALID |
| opcua_cell_allow_list | cell's own allow-list refuses even a CAIN-permitted recipe | as expected | REFUSED:RECIPE_NOT_ON_CELL_ALLOW_LIST |
| final_state | only the authorized recipe took effect | as expected | R-100 |

Not done: Sign&Encrypt security policy, user authentication, PLC write paths, a real controller. Never connect to
live production equipment.
