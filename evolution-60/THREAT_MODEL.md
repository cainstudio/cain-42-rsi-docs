# Threat model

_Generated 2026-11-13T02:59:55Z from the implementation in this repository. Tests: `python3 -m pytest -q tests/test_evolution60_commit.py tests/test_evolution60_live.py tests/test_causal_authority_product.py tests/test_evolution57_causal.py` (run in `/root/e60-venv`, which has `psycopg`)._

| threat | control | residual |
|---|---|---|
| stolen signature / valid-but-unauthorized witness | five separate properties; scope/operation binding | key compromise remains key compromise |
| expired authority | expiry check inside transaction | clock skew on one host |
| revocation race | epoch + deny-list; transaction check | revocation propagation is not distributed |
| resource race | version check + row lock | external systems outside the transaction are not covered |
| dependency substitution | version + digest + max-age | correctly-signed lie is not detectable |
| replay | single-use nonce + unique constraint | nonce store failure must fail closed (tested path) |
| forged receipt | Ed25519 + pinned key | no independent observer |
| evidence tamper | hash + signature + offline verifier | bundle can be withheld |
| hosted tool bypass | restriction-only guard stack | full hosted MCPGate gate is not installed |
| vendor validator compromise | 3-of-4 quorum | all four under one administrative account |
