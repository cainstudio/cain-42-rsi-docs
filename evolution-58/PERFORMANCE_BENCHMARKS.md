# Performance

_Generated from `artifacts/evolution-58/report.json` (2026-11-12T18:49:44Z, git 2ed3038756, host vultr, Python 3.14.4, Terraform v1.16.4, git version 2.53.0, postgres:16-alpine (disposable, tmpfs))._

Reproduce: `python3 scripts/evolution58/run.py --start-pg   # interpreter needs psycopg 3 + cryptography; docker, terraform, git`

| measurement | n | p50_ms | p95_ms | p99_ms | mean_ms |
|---|---|---|---|---|---|
| db_boundary_only_insert | 40 | 62.61 | 69.401 | 70.768 | 63.355 |
| direct_insert_without_cain | 40 | 21.876 | 23.84 | 27.997 | 22.083 |
| governed_fabric_insert | 40 | 77.23 | 108.944 | 132.013 | 82.72 |
| git_direct_push_unhooked_repo | 10 | 27.808 | 32.324 | 32.324 | 28.015 |
| git_governed_push | 10 | 81.142 | 87.103 | 87.103 | 81.256 |
| terraform_direct_apply | 3 | 67.622 | 69.783 | 69.783 | 68.268 |
| terraform_governed_apply | 3 | 156.833 | 161.784 | 161.784 | 156.56 |

Sequential, single client, one host, every sample opens new connections. The PostgreSQL boundary overhead is mostly
the extra connections (token issue + agent session); pooling was not tried. Governed Terraform/Git include propose,
approve, authorize, prepare and adapter re-checks. No concurrency scaling or memory/CPU profile was measured.
