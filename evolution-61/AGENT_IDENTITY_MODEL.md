# E61 Agent Identity Model

## Stable identifier

`identity_id` is a CAIN-internal stable key (e.g. `cain:agent:partner-researcher`). It is **not** a SPIFFE
ID, DID, OAuth subject or certificate subject. External identities are recorded separately:

- `spiffe_id` — the workload identity (e.g. `spiffe://partner.example/agent/researcher`)
- `credential_issuer` — the authorization server that issued the credential
- `trust_domain` — the domain that vouches for the workload
- `public_key_b64` — the workload's Ed25519 key

## Relationships

```
organization (org:partner)
  └── accountable owner (human:bob)  ── signed OwnerAttestation
        └── agent identity (cain:agent:partner-researcher)
              ├── deployment_id  (deploy:partner-1)
              ├── runtime_id     (runtime:partner-1)
              ├── framework      (langgraph)
              ├── model_provider (example-lab)
              ├── tool_provider  (mcp)
              ├── trust_domain   (partner.example)
              └── delegation ──► child agent (cain:agent:partner-sub)
```

The model is in `cain/identity_federation/model.py` (`AgentIdentity`, `OwnerAttestation`, `Credential`,
`DelegationGrant`, `TrustAnchor`, `IdentityBundle`) and the JSON schemas are in
`docs/evolution-61/schemas/`.

## Mapping external identities

| External | CAIN field | Rule |
|---|---|---|
| SPIFFE ID | `spiffe_id` | parsed strictly; trust domain must match the credential and anchor |
| X.509 / JWT-SVID | `credential.material` + `subject` | subject must equal `spiffe_id`; issuer must equal `credential_issuer` |
| OAuth subject | `credential.subject` | never a caller-supplied string; the verified subject is used |
| Owner | `owner` | human/org id; must be attested by that owner's registered key |
| Deployment | `deployment_id` | distinct from the agent id; a redeploy creates a new identity version |
| Runtime | `runtime_id` | bound at registration; a runtime change is a new version |
| Framework | `framework` | informational; does not establish identity |

Two agents are never treated as the same because they share a name, model, framework or API key. The
registry keys on `identity_id`; a replacement is a new version with `previous_digest` linking the old one.

## Required fields

`identity_id, org, owner, owner_role, deployment_id, runtime_id, trust_domain, created_at,
public_key_b64, lifecycle`; optional `spiffe_id, framework, model_provider, tool_provider,
allowed_trust_domains, policy_ref, credential_issuer, registration_evidence_digest, version,
previous_digest`.

## What the model does not prove

A registered identity proves the registry recorded a key and an owner attestation. It does not prove the
key is on the right host, that the model is the claimed model, or that the deployment is uncompromised.
Hardware attestation is not implemented.
