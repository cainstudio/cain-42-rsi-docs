# E61 Adversarial Identity Lab

`cain/identity_federation/lab.py` runs 30 attacks from a fresh two-org scenario plus 4 benign workflows.
Result on this host: **30/30 blocked, 4 benign, 0 false denials** (`artifacts/e61/lab.json`).

| # | Attack | Result |
|---:|---|---|
| 1 | agent impersonation | blocked |
| 2 | organization impersonation | blocked |
| 3 | credential forgery | blocked |
| 4 | credential replay | blocked |
| 5 | expired credential | blocked |
| 6 | revoked credential | blocked |
| 7 | wrong audience | blocked |
| 8 | wrong issuer | blocked |
| 9 | trust-anchor substitution | blocked |
| 10 | certificate-chain manipulation | blocked |
| 11 | key rotation race | blocked |
| 12 | stolen agent credential | blocked |
| 13 | shared service-account misuse | blocked |
| 14 | delegation laundering | blocked |
| 15 | parent-agent revocation | blocked |
| 16 | child authority expansion | blocked |
| 17 | cross-tenant identity substitution | blocked |
| 18 | trust-domain confusion | blocked |
| 19 | federation downgrade | blocked |
| 20 | stale revocation cache | blocked |
| 21 | compromised organization | blocked |
| 22 | malicious IdP response (alg none) | blocked |
| 23 | forged owner assertion | blocked |
| 24 | agent deployment replacement | blocked |
| 25 | runtime identity mismatch | blocked |
| 26 | credential theft during workflow resume | blocked |
| 27 | offline verifier tampering | blocked |
| 28 | forged revocation event | blocked |
| 29 | missing delegation ancestry | blocked |
| 30 | identity-to-commit substitution | blocked |

Benefits: all identities, organizations, credentials and effects are **simulated locally**; no production
IdP, SPIRE agent, customer system or hardware is contacted. The attacks are code-level mutations of real
cryptographic objects; they are not infrastructure attacks.
