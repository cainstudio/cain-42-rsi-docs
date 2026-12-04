# Database governance (PostgreSQL)

_Generated from `artifacts/evolution-58/report.json` (2026-11-12T18:49:44Z, git 2ed3038756, host vultr, Python 3.14.4, Terraform v1.16.4, git version 2.53.0, postgres:16-alpine (disposable, tmpfs))._

Reproduce: `python3 scripts/evolution58/run.py --start-pg   # interpreter needs psycopg 3 + cryptography; docker, terraform, git`

| scenario | attack | committed | expected | result | reason | note |
|---|---|---|---|---|---|---|
| authorized_insert | control | True | True | as expected |  |  |
| authorized_update | control | True | True | as expected |  |  |
| write_outside_delegation | yes | False | False | as expected | RESOURCE_NOT_DELEGATED |  |
| direct_db_write_without_token | yes | False | False | as expected | CAIN_NO_COMMIT_AUTHORIZATION |  |
| forged_token | yes | False | False | as expected | CAIN_UNKNOWN_TOKEN |  |
| resource_substitution | yes | False | False | as expected | CAIN_TOKEN_BOUND_TO_ANOTHER_OPERATION |  |
| parameter_modification | yes | False | False | as expected | CAIN_PARAMETERS_DIFFER_FROM_AUTHORIZATION |  |
| revocation_during_execution | yes | False | False | as expected | CAIN_AUTHORITY_REVOKED_AT_COMMIT |  |
| previously_authorized_after_revocation | yes | False | False | as expected | AUTHORITY_CHAIN_INVALID,DELEGATION_REVOKED@1 |  |
| token_expires_before_commit | yes | False | False | as expected | CAIN_TOKEN_EXPIRED_AT_COMMIT |  |
| concurrent_policy_update | yes | False | False | as expected | CAIN_POLICY_CHANGED_AT_COMMIT |  |
| sequential_replay | yes | False | False | as expected | CAIN_TOKEN_NOT_CURRENT | first use committed=True |
| concurrent_replay_same_token | yes | False | False | as expected | commits per race: [1, 1, 1, 1, 1, 1, 1, 1, 1, 1] | two agent transactions with one token on one row key; PostgreSQL serializes them |
| commit_vs_revoke_races | yes | False | False | as expected | violations=0/10 | a commit is allowed only if it is ordered before the revocation |
| delete_without_approval | yes | False | False | as expected | HIGH_RISK_ACTION |  |
| delete_with_bound_approval | control | True | True | as expected |  |  |
| agent_truncate | yes | False | False | as expected | permission denied for table orders |  |
| agent_disable_trigger | yes | False | False | as expected | must be owner of table orders |  |
| agent_replication_role | yes | False | False | as expected | permission denied to set parameter "session_replication_role" |  |
| agent_create_table | yes | False | False | as expected | permission denied for schema public |  |
| agent_read_token_table | yes | False | False | as expected | permission denied for table tokens |  |
| superuser_bypass_documented | yes | True | True | as expected | owner role disables triggers | KNOWN BYPASS: guarantee covers non-owner roles only |
| raw_sql_classification | yes | False | False | as expected | [true, false, false, true] |  |

Roles: `agent_app` (DML on governed tables only), `cain_boundary` (issues/revokes tokens via SECURITY DEFINER
functions), `cain_reader` (observer, read-only). **Direct-access bypass:** the table owner or a superuser can set
`session_replication_role = replica` or disable triggers and write without a token (`superuser_bypass_documented`).
The guarantee covers connections that use the non-owner agent role; agent SQL for writes is never executed
(structured operations only; `classify_sql` is a coarse classifier for raw read SQL).
