# Proof-carrying software changes

Code: `cain/assurance/e56/pcc.py`; verifier: `scripts/evolution56/verify_change_manifest.py` (imports no CAIN code; needs `cryptography`).

A bundle directory contains `manifest.json` (signed), `artifact.tar.gz` (deterministic tar: sorted, mtime 0, uid/gid 0, gzip mtime 0), `provenance.intoto.json` (in-toto Statement v1, SLSA provenance v1 predicate shape, subject = artifact digest, external parameters = source commit + patch digest), `sbom.cdx.json` (CycloneDX 1.5), and one JSON file per evidence section: tests, formal, security_scan, mutation, compatibility, performance.

The manifest binds: change digest, class, paths, proposer, source commit, artifact digest and per-file digests, dependency versions, each evidence file's SHA-256 and status, approval records (approver, Ed25519 signature over the digest, expiry), the release signer, the rollback reference.

The verifier requires: manifest signature by the **pinned** release key (keys inside the manifest are never trusted), artifact/provenance/SBOM digests, provenance subject = artifact and bound to the change digest, every section present with matching digest and status PASS, enough distinct approvals for the class (STANDARD 1, SECURITY 1, KERNEL 2) from keys in the operator-supplied keyring, approver ≠ proposer, signer ≠ proposer, approvals not expired at manifest time.

The deployer additionally rebuilds the deterministic artifact from the release directory and refuses if it differs from the verified artifact (`RELEASE_IS_NOT_THE_VERIFIED_ARTIFACT`).

Claims not made: no SLSA build level (non-isolated builder on the development host); the rebuild check is same host, separate process — not an independent rebuild; the verifier checks signatures and digests, it does not re-run tests.

```
python3 scripts/evolution56/verify_change_manifest.py artifacts/evolution-56/change-bundles/v2 \
    --keyring artifacts/evolution-56/change-bundles/v2.keyring.json
```
