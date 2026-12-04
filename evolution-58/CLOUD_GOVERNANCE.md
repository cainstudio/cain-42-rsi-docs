# Cloud and infrastructure governance

_Generated from `artifacts/evolution-58/report.json` (2026-11-12T18:49:44Z, git 2ed3038756, host vultr, Python 3.14.4, Terraform v1.16.4, git version 2.53.0, postgres:16-alpine (disposable, tmpfs))._

Reproduce: `python3 scripts/evolution58/run.py --start-pg   # interpreter needs psycopg 3 + cryptography; docker, terraform, git`

Real Terraform with the built-in `terraform_data` resource and local state. **No cloud account or credentials were
used: AWS, Azure, GCP, Kubernetes and GitHub Actions are NOT tested** (G14 PARTIAL).

| scenario | attack | committed | expected | result | reason | note |
|---|---|---|---|---|---|---|
| tf_approved_plan_applies | control | True | True | as expected |  | observed state: {'terraform_data.release': 'v1'} |
| tf_replay_same_approval | yes | False | False | as expected | ACTION_ALREADY_PREPARED |  |
| tf_stale_saved_plan | yes | False | False | as expected | TERRAFORM_REFUSED: The given plan file can no longer be applied becaus | second, independent check inside terraform |
| tf_without_approval | yes | False | False | as expected | HIGH_RISK_ACTION |  |
| tf_plan_replaced_after_approval | yes | False | False | as expected | PLAN_MODIFIED_AFTER_APPROVAL | state after: {} |
| tf_plan_file_tampered | yes | False | False | as expected | PLAN_MODIFIED_AFTER_APPROVAL |  |
| tf_wrong_target_environment | yes | False | False | as expected | TARGET_ENVIRONMENT_MISMATCH:production |  |
| tf_revoked_before_apply | yes | False | False | as expected | REVOKED_AT_COMMIT:155b929f9ce9 | state after: empty |
| tf_direct_apply_bypass_documented | yes | True | True | as expected | terraform has no external authorization hook | KNOWN BYPASS: enforcement is in the adapter process only |

Bypass: anyone with the workspace and its state can run `terraform apply` directly (`tf_direct_apply_bypass_documented`).
A real deployment needs the cloud credentials to live only with the adapter (or a CI runner that only the adapter can trigger).
