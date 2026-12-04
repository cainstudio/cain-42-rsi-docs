# Open-source protocol

_Generated 2026-11-13T02:59:55Z from the implementation in this repository. Tests: `python3 -m pytest -q tests/test_evolution60_commit.py tests/test_evolution60_live.py tests/test_causal_authority_product.py tests/test_evolution57_causal.py` (run in `/root/e60-venv`, which has `psycopg`)._

Schemas are versioned and documented here: `cain60.authority.witness.v1`, `cain60.commit.decision.v1`,
`cain60.commit.receipt.v1`, `cain60.commit.bundle.v1`, `cain57.causal-evidence-bundle.v1`.

Published/reusable: `witness.py` (stdlib + cryptography), `commit_adapters.py`, `e60_offline_verify.py` (no CAIN
imports), `scripts/evolution57/verify_causal_bundle.py`, and the CAG product runner.

Not yet published as a standalone open-core archive; the repository root NOTICE still governs licensing. Independent
implementations can verify bundles and build adapters from these specs, but no SDK or conformance suite is packaged.
