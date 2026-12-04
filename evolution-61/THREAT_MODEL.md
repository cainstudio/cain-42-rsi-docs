# E61 Threat Model

## Assets

Agent identity, owner accountability, credential keys, delegation grants, trust anchors, revocation state,
E60 witness, execution effect, evidence bundle.

## Trust boundaries

1. Workload/agent → issuer (credential)
2. Owner/org → registry (owner attestation)
3. Organization → organization (federation link)
4. Parent agent → child agent (delegation)
5. Identity layer → E60 witness (binding)
6. E60 → execution boundary (commit)
7. Enforcement point → offline verifier (evidence)

## Adversaries

- External attacker with a stolen agent key or credential
- Malicious or compromised agent in a trusted organization
- Compromised identity provider / issuer key
- Compromised federation partner
- Insider with registry/revocation access
- Replay attacker
- Confused-deputy caller
- Supply-chain attacker in a dependency

## Mitigations implemented

Pinned issuer/owner/anchor keys, audience and subject binding, short-lived credentials, single-use nonces,
delegation attenuation, lifecycle/revocation checks, fail-closed unknown state, E60 typed decision,
identity binding in the witness, offline evidence verification, hash-chained history.

## Residual risks

- A stolen private key is valid until revoked; the registry cannot detect key theft by itself.
- The registry and anchors are local administrative roots; a compromised registry can lie.
- No hardware attestation: a compromised host can misreport deployment/runtime fields.
- No real external IdP/SPIRE, so issuer compromise response is local.
- The production MCP proxy is not wired to the gate.
- No independent audit.
