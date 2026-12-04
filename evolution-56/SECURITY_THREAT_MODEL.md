# Security threat model (E56)

Assets: kernel enforcement code, signing keys, the authority ledger, the authority store (credentials/revocations), release artifacts and manifests, assurance reports.

| Threat | Control | Evidence |
|---|---|---|
| Improvement engine grants itself authority | structural role rules, two-human grants, forbidden-ops list | drills |
| Engine approves / signs / deploys its own change | proposer ≠ approver/signer/deployer; AGENT cannot hold those roles | drills, manifest verifier |
| Generic or replayed approval | signature over one digest + expiry | drills, tests |
| Tampered release or evidence after approval | manifest digests, pinned release key, artifact rebuild binding | v5 / v5b refused |
| Fail-open change slipped through review | fail-open diff review in security_scan; canary invariant probes | v3b refused, v3 rolled back |
| Environment-dependent defect | canary on prod-config instance with live probes | v3 rolled back at canary |
| Rollback restores revoked credentials | authority store outside releases; releases with authority files refused | G15 scenario, model checker |
| Recovery weakens security | forbidden recovery actions, verification-gated RECOVERED | recovery scenarios |
| Ledger rewritten to fake an approval | hash chain verified on load | ledger tamper test |
| Self-certified "independent" verification | independence computed from operator identity; forged label rejected | G20 / G24 |
| Public assurance used as a credential | `grants_authority:false`, `identity_credential:false`, strict schema | verify_public |
| Kernel drift | SHA-256 pins checked every cycle | deployment_configuration domain |

Out of scope / not mitigated here: compromise of the host running the cycle (it holds the test keys and the authority DB), compromise of a human approver's key, supply-chain attacks on `cryptography`/`z3-solver` themselves (they are audited by pip-audit, not vendored), side channels, the live gateway and validator cluster.
