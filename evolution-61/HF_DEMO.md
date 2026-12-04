# E61 Hugging Face Demonstration

## Status

A static, clearly labelled simulation is added at `integrations/huggingface-space/static/e61.html`.
It renders the quickstart transcript (`e61-demo.json`) and labels every organization, key and credential
as simulated.

## What it shows

1. Two independent organizations (`org:acme`, `org:partner`) with separate anchors.
2. Two agent identities with separate keys and a signed owner attestation.
3. A software-issued credential and a bounded delegation.
4. A permitted cross-organization MCP read that commits.
5. Credential revocation and a rejected second call.
6. The offline verifier result (`VALID` on the original bundle).

## What it does not show

- No real enterprise identity provider.
- No real SPIFFE/SPIRE agent.
- No production credentials, customer data or hardware.
- No live server-side execution: the page is a precomputed transcript, not a live engine.

The page says **SIMULATED** at the top and in every step. Do not present it as a production federation.
