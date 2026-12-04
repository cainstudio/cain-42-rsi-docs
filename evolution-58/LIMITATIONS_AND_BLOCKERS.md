# Limitations and blockers

- One host, disposable PostgreSQL in Docker, local terraform state. Nothing multi-host, nothing in a cloud account.
- Stated bypasses: PostgreSQL owner/superuser; filesystem access to the bare repository; direct terraform apply.
- Terraform enforcement is in the adapter process; no hook inside terraform; a revocation during apply is not stopped.
- Observer is CAIN-operated; evidence is OBSERVED, not independently verified. No external review or audit.
- Papers not re-read for E58; competitors not executed.
- Websites and Hugging Face Space not updated (owner deploy). E58 not in the open-core release (owner decision).
- Blocked: cloud provider adapters (no credentials), independent observer/witness (no outside operator).
