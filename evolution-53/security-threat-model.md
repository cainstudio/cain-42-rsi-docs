# Security threat model

| Threat | Control | Residual |
|---|---|---|
| caller-supplied tenant | server-side org from token | token theft |
| cross-tenant read/write | every query scoped by org | single DB process |
| privilege escalation | role checks; delegation subset | org_admin is broad |
| circular delegation | parent chain + self checks | simplified model |
| self-approval | distinct approver + self check | approver identity is a string |
| revocation race | hook advances capability epoch | offline node until TTL |
| bulk scope escape | whole-batch validation | none observed |
| policy weakening | mandatory_deny union | no formal policy language |
| audit tampering | hash chain | operator can rewrite the DB |
