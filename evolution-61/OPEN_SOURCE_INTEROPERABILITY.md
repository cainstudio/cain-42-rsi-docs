# E61 Open-Source Interoperability

## Package

`cain/identity_federation/` is usable without CAIN Studio or a hosted service:

- `model.py` — identity, owner, credential, delegation, anchor, bundle
- `registry.py` — ownership and append-only history
- `workload.py` — SPIFFE ID, JWT-SVID, X.509-SVID, mTLS, SPIRE adapter boundary
- `federation.py` — explicit two-org trust links
- `delegation.py` — chain issuance and attenuation verification
- `revocation.py` — revocation and fail-closed cache
- `commit_binding.py` — E60 binding and MCP gate
- `verifier.py` — offline verifier
- `lab.py`, `invariants.py`, `bench.py`, `failure_model.py`, `quickstart.py`, `cli.py`

## Schemas

`docs/evolution-61/schemas/*.schema.json` (JSON Schema 2020-12). The schemas describe the wire objects;
they do not by themselves prove signatures or authorization.

## Dependencies

Python 3.14; `cryptography` for Ed25519/X.509/TLS. No CAIN Studio dependency, no paid service, no network
call in the verifier. License compatibility with the repository license must be confirmed by the project
owner before publication; no license is changed by E61.

## Developer quickstart (8 steps)

```bash
python3 -m cain.identity_federation.cli demo --out /tmp/e61
```

This registers a test agent with a distinct identity, issues a software credential, delegates bounded
authority, executes a permitted MCP read, revokes the credential, demonstrates the next call is rejected,
and runs the standalone offline verifier. The script is `cain/identity_federation/quickstart.py`; the test
`test_quickstart_is_reproducible_and_standalone_verifier_agrees` reproduces it in a subprocess.

## What is not open

No real SPIRE, no hosted identity provider, no production keys. The quickstart uses generated test keys
and writes only public anchors/owner keys plus the signed bundle.
