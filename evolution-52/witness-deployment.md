# Witness deployment

Local development (two processes, level 1):

```bash
python3 -c "from cain.evidence.witness import Witness; ..."   # see scripts/evidence/
```

Production guidance: one witness per administrative domain, own key custody (HSM or offline), own
storage of accepted checkpoints, own uptime monitoring. Do not co-locate witness keys with the log
operator. There is no paid requirement.

Blocked: no external operator has deployed a witness; the public sample is explicitly local.
