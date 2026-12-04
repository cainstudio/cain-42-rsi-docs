# Auditor toolkit

`auditor-kit/cain_evidence_verify.py` — standalone, imports no CAIN, needs only `cryptography`.

```bash
python3 cain_evidence_verify.py verify artifacts/evolution-52/valid/bundle.json --pins artifacts/evolution-52/valid/pins.json
python3 cain_evidence_verify.py inspect artifacts/evolution-52/valid/bundle.json
python3 cain_evidence_verify.py merkle-demo --n 8
```

Sample bundles: valid, tampered, equivocation, revoked, incomplete, missing-witness. Each has the
expected verdict and exit code (see `conformance-testing.md`).
