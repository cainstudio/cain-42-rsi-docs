# Open-source audit

Runtime dependencies of the SDK: Python stdlib, `cryptography` (Apache-2.0/BSD). `formal.py`: `z3-solver` (MIT). Node verifier: Node built-ins only. AgentDojo (MIT) is used only by the benchmark harness, installed in a separate venv, not vendored. Vendored code: `cain/authority/budget.py` (this repository). No third-party code was copied from the researched projects.

Open by design: engine, commit boundary, SDK export, demo, both verifiers, lab, formal models. Nothing requires a CAIN account or CAIN-hosted infrastructure. E57 is not yet included in an open-core release archive (E54/E55 pipeline); that is a separate publishing step.
