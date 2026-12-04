# CAIN-42 Evolution 61 — Federated Agent Identity & Trust Fabric

**Starting commit:** `043028657ea708829881bd341b3a47b40653d859` (branch `evolution-47-48-49`).
**Implementation commit:** `51405856a`; see `git log --oneline --grep=E61 -1` for the tip.
**Status:** implementation complete for the software-issued identity layer; real SPIRE, external IdPs,
hardware attestation and third-party certification are **not** implemented.

## The five questions

1. WHO IS THIS AGENT? — `cain/identity_federation/model.py`, `registry.py`, `workload.py`
2. WHO IS ACCOUNTABLE? — owner attestation signed by a registered human/org key, never by the agent
3. WHO GAVE IT AUTHORITY? — signed delegation grants with attenuation, `delegation.py`
4. IS IT STILL VALID? — credential expiry, revocation registry, fail-closed unknown state
5. CAN THE BOUNDARY VERIFY IT? — `commit_binding.py` binds identity to the E60 Authority Witness and
   refuses execution unless the E60 decision is `ALLOW_COMMIT`; `verifier.py` is the offline check.

## Run it

```bash
python3 -m cain.identity_federation.cli demo
python3 -m cain.identity_federation.cli verify /tmp/e61-demo/bundle.json \
  --anchors /tmp/e61-demo/anchors.json --owners /tmp/e61-demo/owners.json \
  --audience cain-mcp --resource-org org:acme
python3 -m cain.identity_federation.cli lab
python3 -m cain.identity_federation.cli invariants
python3 -m cain.identity_federation.cli bench
python3 -m cain.identity_federation.cli spire
python3 -m pytest tests/test_e61_*.py -q
```

## Measured results on this host (2026-11-13)

- E61 tests: **35 passed** (`pytest tests/test_e61_*.py`).
- Attack lab: **30/30 attacks blocked**, **4 benign workflows**, **0 false denials** (`artifacts/e61/lab.json`).
- Invariants: **15/15 held**; Z3 finds no counterexample for the three modelled relations (`artifacts/e61/invariants.json`).
- Offline verifier: `VALID` on the quickstart bundle; tamper/expiry/unknown-anchor/unknown-revocation produce typed failures.
- Failure matrix: **13 scenarios**, 11 denied/blocked; the 2 allowed are the baseline and a future-dated revocation before its effective time (`artifacts/e61/failure_matrix.json`).
- Performance: 100 / 1,000 / 10,000 identities; local p50 credential verification ~0.41–0.47 ms (`artifacts/e61/bench.json`).

## What is real vs not

| Area | Classification |
|---|---|
| Ed25519 identity, owner attestation, delegation, revocation | IMPLEMENTED_AND_TESTED |
| JWT-SVID validation (real JWS) | IMPLEMENTED_AND_TESTED |
| X.509-SVID validation + real local mTLS handshake | IMPLEMENTED_AND_TESTED |
| Two independent local trust domains, signed federation link | IMPLEMENTED_AND_TESTED |
| E60 identity binding + commit-time revalidation | IMPLEMENTED_AND_TESTED |
| MCP execution-boundary identity gate | IMPLEMENTED_AND_TESTED (local boundary) |
| Real SPIRE agent/server integration | BLOCKED (not installed) |
| External IdP / SCIM / OIDC SSF / CAEP transport | NOT_IMPLEMENTED |
| Hardware attestation | NOT_IMPLEMENTED |
| Independent third-party audit | NOT_OBTAINED |

Read `LIMITATIONS_AND_UNVERIFIED_CLAIMS.md` before quoting any of this publicly.
