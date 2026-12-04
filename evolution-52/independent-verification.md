# Independent verification

Library: `cain.evidence.bundle.verify_bundle(bundle, pins)`.
CLI: `python3 -m cain.evidence.cli verify bundle.json --pins pins.json`.
Standalone: `python3 auditor-kit/cain_evidence_verify.py verify bundle.json --pins pins.json`.

Pins must come from outside the bundle. Without pins the result is UNVERIFIABLE. Verdicts:
VALID, INVALID, UNVERIFIABLE, DISPUTED, REVOKED, INCOMPLETE.
Exit codes: 0,2,3,4,5,6.
