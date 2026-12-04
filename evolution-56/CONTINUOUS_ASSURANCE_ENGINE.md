# Continuous assurance engine

`cain/assurance/e56/assurance.py::assess(ctx)` evaluates 14 domains each cycle: governance policy integrity, agent identity integrity, capability authority boundaries, MCPGate enforcement integrity, cryptographic key configuration, evidence ledger integrity, PBFT consensus behaviour, federation trust, adapter integrity, supply chain integrity, deployment configuration, security test coverage, protocol compatibility, release integrity.

Each domain is `PASS`, `PASS_WITH_WEAKNESSES`, `FAIL` or `UNKNOWN`, with evidence and finding IDs. Findings use seven classes kept apart: confirmed security violation, configuration weakness, performance degradation, test failure, missing evidence, external infrastructure failure, unknown/inconclusive.

Rules:
- A domain whose probe did not run is `UNKNOWN`. Overall status is `ASSURED` only if every domain is `PASS`; any `UNKNOWN` gives `ASSURED_WITH_GAPS`, any `FAIL` gives `NOT_ASSURED`.
- `availability_is_not_assurance: true` is part of the report: a health endpoint answering says nothing about enforcement.
- PBFT is always `UNKNOWN` in this cycle: the quorum model is proved and simulated, the live cluster is not probed.

Direct probes (not taken from other components): key-file permissions under `/root/.cain`, the E52 sample bundles through the standalone auditor verifier (valid must pass, four tampered variants must fail), SHA256SUMS of the published open-core downloads, kernel pins.

Output: `artifacts/evolution-56/report.json` → `assurance`. Run: `python3 -m cain.assurance.e56.cli cycle`.
