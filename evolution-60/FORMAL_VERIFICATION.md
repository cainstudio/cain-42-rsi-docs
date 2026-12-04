# Formal verification

_Generated 2026-11-13T02:59:55Z from the implementation in this repository. Tests: `python3 -m pytest -q tests/test_evolution60_commit.py tests/test_evolution60_live.py tests/test_causal_authority_product.py tests/test_evolution57_causal.py` (run in `/root/e60-venv`, which has `psycopg`)._

E57's executable Z3 suite covers delegation attenuation, commit-time authority, revocation, replay and related
properties (`cain/causal_authority/formal.py`; `tests/test_evolution57_causal.py` reports 7/7 proved and a model
check to depth 9).

E60 properties P1-P15 are mapped to tests, not all to a formal model:
implemented/tested: P1, P2, P3, P4, P5 (file/resource), P6, P7, P8, P9, P10, P13, P14, P15.
not formally modelled: P11 (workflow retry), P12 (resumed workflow) — no durable workflow engine exists here.
`P15` (signature alone is not authorization) is executed as a test: an authentic but out-of-scope witness returns
DENY_COMMIT.

A passing model does not prove the production implementation; the model boundary is the E57 graph, not the gateway.
