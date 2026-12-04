# E58 acceptance report

_Generated from `artifacts/evolution-58/report.json` (2026-11-12T18:49:44Z, git 2ed3038756, host vultr, Python 3.14.4, Terraform v1.16.4, git version 2.53.0, postgres:16-alpine (disposable, tmpfs))._

Reproduce: `python3 scripts/evolution58/run.py --start-pg   # interpreter needs psycopg 3 + cryptography; docker, terraform, git`

Gate counts: `{"NOT_TESTED": 1, "PARTIAL": 7, "PASS": 22}`.

| gate | status | title | detail |
|---|---|---|---|
| G1 | PARTIAL | Fresh research with verified sources | repositories re-verified via GitHub API (research_sources.json); papers carried from E57 (2026-11-12), not re-read |
| G2 | PASS | Repository forensic baseline | FORENSIC_BASELINE.md; E47-E57 suites re-run |
| G3 | PARTIAL | Competitive comparison grounded in source | comparison from repository metadata + docs; competitor source not executed |
| G4 | PASS | Universal execution request schema | cain/execution_fabric/fabric.py parse_request (strict) |
| G5 | PASS | Commit-time authorization | PostgreSQL deferred commit trigger |
| G6 | PASS | Bound to exact operation and resource | row key + column digest; ref/old/new; plan digest |
| G7 | PASS | Expired authorization rejected |  |
| G8 | PASS | Revoked authorization rejected |  |
| G9 | PASS | Resource substitution rejected |  |
| G10 | PASS | Commit-time races tested | violations=0/10 |
| G11 | PASS | Real database adapter | PostgreSQL 16 (disposable container) |
| G12 | PASS | Unauthorized DB writes cannot commit via governed adapter | 23/23 scenarios as expected |
| G13 | PASS | Direct-access bypass documented | bypasses demonstrated, not hidden |
| G14 | PARTIAL | Real cloud/infrastructure adapter | real terraform 1.x, built-in terraform_data, local state; no cloud account/credentials: AWS/Azure/GCP/K8s NOT tested |
| G15 | PASS | Deployment approval bound to plan/artifact digest |  |
| G16 | PARTIAL | Supply-chain provenance verified | artifact + SBOM digests bound and re-derived at push; no Sigstore/in-toto/SLSA verification in this adapter |
| G17 | NOT_TESTED | Real agent-framework integration | E55 ran LangGraph end-to-end against E51; not re-run through the E58 fabric |
| G18 | PASS | Delegation attenuation tested | E57 depth containment 2/4/8/16 (tests/test_evolution57_causal.py); fabric uses the same chain |
| G19 | PASS | Information-flow restrictions tested | E57 flow policy (same engine); no new E58 flow scenarios |
| G20 | PASS | Effect evidence generated | {"nodes": 13, "digest": "6e496714af646985204073dce92e216e2107305ebecaf9dffcc6cc18d8e03bee"} |
| G21 | PARTIAL | Evidence independently verified | standalone verifier (no CAIN imports): VERIFIED / OBSERVED_BY_CAIN_OPERATED_OBSERVER; observer is CAIN-operated |
| G22 | PASS | Evidence tampering detected | NODE_ID_MISMATCH:d1f682d27584,NODE_SIGNATURE_INVALID:d1f682d27584,OBSERVATION_CONTRADICTS_EFFECT |
| G23 | PASS | Adversarial bypass suite executed | 37/37 attacks behaved as expected (3 are documented bypasses that succeed) |
| G24 | PASS | Existing CAIN tests remain passing | 273 passed, 1 skipped (system python: E47-E58 + action_commit/kernel suites); tests/test_evolution58_fabric.py 9/9 incl. PostgreSQL in the psycopg venv, twice against one DB |
| G25 | PASS | Performance benchmark | p50/p95/p99 in report.json bench |
| G26 | PASS | Offline developer workflow | one command, local only (docker, terraform, git) |
| G27 | PARTIAL | Open-source functionality without paid infra | runs without CAIN Studio; E58 not yet packaged into the open-core release (owner decision) |
| G28 | PARTIAL | Public docs describe implementation | repo docs only; websites/HF not updated (owner deploy) |
| G29 | PASS | Production limitations documented | LIMITATIONS_AND_BLOCKERS.md |
| G30 | PASS | Final forensic assessment | ACCEPTANCE_REPORT.md |

No gate passes on documentation alone. BLOCKED/PARTIAL/NOT_TESTED gates stay that way until their evidence exists.

## Grades (A-F)
| area | grade | evidence |
|---|---|---|
| Commit-time authorization | B+ | DB-internal re-check at COMMIT, races measured; terraform only adapter-side |
| Database governance | B+ | 23 PostgreSQL scenarios; owner/superuser bypass |
| Cloud governance | D | real terraform locally; no cloud provider |
| Supply chain | C | digest binding; no cosign/in-toto/SLSA |
| Delegation / information flow | B | inherited from E57 |
| Effect evidence | B- | offline-verifiable; CAIN-operated observer; PG only |
| Agent interoperability | D | not wired to E51 adapters |
| Adversarial resistance | B | finite suite, one host |
| Performance | C | p50/p95/p99 sequential only |
| Developer experience | C+ | one command; not reproduced by an outsider |
| Production readiness | D | single host, no external review, no HA |

## Ten next tasks
1. Wire E51 adapters to emit E58 requests; re-run LangGraph end-to-end through the fabric.
2. Cosign + in-toto verification in the git adapter.
3. A cloud adapter with real (sandbox-account) credentials held only by the adapter.
4. Signed observers for git and terraform effects.
5. Bind the policy digest in the git hook.
6. Connection pooling + concurrency benchmark.
7. Kubernetes admission-webhook boundary.
8. HTTP API adapter with prepare/dispatch/observe/reconcile/compensate.
9. Package `cain/execution_fabric` for open core (owner decision).
10. Outside reproduction of `scripts/evolution58/run.py`.
