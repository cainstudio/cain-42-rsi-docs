# Threat model

Trusted: the database owner, the git server admin, the terraform workspace owner, the E57 engine and boundary keys.
Attacker: the agent (and anything it controls: its SQL session, its git client, its plan files, timing).
In scope and tested: forged/replayed/substituted tokens, changed parameters, revocation/expiry/policy change before
commit, plan swap/tamper, wrong environment, artifact swap, agent-role DDL/TRUNCATE/trigger tampering.
Out of scope (stated bypasses): DB owner/superuser, filesystem access to the bare repo, direct terraform with the
same credentials, compromise of the CAIN engine/boundary keys, a revocation landing mid-`terraform apply`.
