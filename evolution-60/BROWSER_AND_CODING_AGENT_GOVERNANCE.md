# Browser and coding agent governance

_Generated 2026-11-13T02:59:55Z from the implementation in this repository. Tests: `python3 -m pytest -q tests/test_evolution60_commit.py tests/test_evolution60_live.py tests/test_causal_authority_product.py tests/test_evolution57_causal.py` (run in `/root/e60-venv`, which has `psycopg`)._

Coding: local Git adapter is real (parent-commit binding, commit hash receipt). It does **not** push, sign a release
or deploy. A production coding adapter must bind commit digest, artifact digest, environment and policy state.

Browser/payment: **BLOCKED**. No controlled browser or payment sandbox was available. No form, purchase or payment
claim is made. The witness schema can bind page state/amount/destination, but no adapter exists.
