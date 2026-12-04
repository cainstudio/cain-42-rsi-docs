# Merkle proofs

RFC 6962-style. Inclusion proofs are verified for every index/size pair up to 24 in tests.
Consistency proofs are generated with the complete-subtree flag from RFC 6962 and verified with the
standard verifier. A forged root, swapped leaf, wrong index or truncated proof fails.

The standalone auditor re-implements the same algorithms without importing CAIN; both agree on all
sample bundles.
