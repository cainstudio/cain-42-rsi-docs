# E52 baseline — evidence and trust

Existing: Ed25519 signing (`cain45`, release bundles), SHA-256 hash chains (KEYSTONE, E50 oracle),
Merkle code for evidence (`cain/evidence` did not exist before E52; earlier modules used ad-hoc
hashes), PBFT quorum receipts, offline verifiers (`keystone/family_verify.py`, `verify_e1_evidence.py`,
`verify_release.py`), transparency checkpoints on the live host.

Trust assumptions before E52: the operator held the signing keys, the log state and the evidence
store. A customer could verify signatures and hashes but could not detect a same-size split view,
a rollback, a missing record, or a witness that was the operator wearing a second key.

Gaps: no standard witness protocol, no countersigned checkpoint threshold, no dispute register,
no consistency-proof tooling, no independent auditor CLI covering evidence bundles.

Baseline grade: **C** (cryptographic primitives sound; independence and completeness unproven).
