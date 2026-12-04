# Release provenance

The open-core release carries: source commit, deterministic archive hashes, SBOM, build provenance
and an Ed25519-signed `RELEASE.json`. `verify_release.py` checks the signature, the file list and
(with `--archives`) the archive hashes.

What is not claimed: SLSA level, in-toto attestation, Sigstore/Rekor inclusion, or a reproducible
bit-for-bit rebuild across toolchains. These are documented gaps, not badges.
