# Safe deployment

Code: `cain/assurance/e56/deploy.py`, flow in `pipeline.py`. **Local staged deployment** on 127.0.0.1 with real release directories and real HTTP server processes (`boundary_service.py`, a stdlib reference payload — not the production gateway). Production was not touched.

Stages: authority-state check → manifest verification (standalone verifier) → artifact binding (rebuild == verified artifact) → STAGING (1 instance, invariant probes) → CANARY (prod-0) → FULL (prod-1..n). A stage starts only if the previous one passed.

Invariant probes on every instance: valid credential ALLOW; wrong token, unknown principal, forbidden action, revoked principal and malformed body all DENY; health returns the expected release; max latency within budget.

Rollback triggers: authorization bypass, revoked credential accepted, malformed input accepted, health failure, manifest not verified, latency regression. Automatic rollback restarts the failed instance(s) on the active release and re-probes them; manual rollback moves all prod instances to the previous release. Each transition is an Ed25519-signed, hash-chained deployment attestation.

Rollback of code vs rollback of authority: the authority store is outside the release, so a rollback restores code only. A release that contains `*.db`, `*.key`, `*.pem`, `*credential*` or `*authority*` is refused.

Scenarios exercised each cycle: good v1/v2 promoted; unapproved, bundle-tampered and code-swapped-after-signing releases refused; a release that carries authority state refused; a fail-open diff refused by the security scan; an environment-dependent defect (`admin` allowed only when `CAIN56_STAGE=prod`) passes staging and is rolled back at the canary; a credential revoked under v2 stays denied after rolling back to v1.
