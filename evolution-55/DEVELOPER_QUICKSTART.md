# Quickstart

```bash
pip install cryptography httpx pytest
python3 -m pytest tests/test_evolution55_federation.py -q
python3 -c "from cain.federation.core import Node, LocalPolicy; print('ok')"
```

Two-node demo: create `Node("org-a")` and `Node("org-b")`, `accept_trust`, `issue_cross_org_grant`,
`authorize_cross_org`, then `build_evidence_envelope` and `verify_evidence_envelope` with the pinned
signer. See the tests for exact calls.
