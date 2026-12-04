# Evolution 68 — Agentic 75 as governed work units

## Integration

The workforce can execute any **DELIVERABLE** Agentic 75 SKU as a governed task:

```
operation: "a75_task"
capability: "A75"
params: {"sku": "CAIN-A75-001"}
```

The worker holds the grant and ticket. It sends a signed `A75_REQUEST` bound to its task ticket; the coordinator
checks the ticket, the SKU (must exist and be `DELIVERABLE`) and then runs the real engine through
`cain_agentic_products.deliver.deliver`. The worker receives the engine outcome, signs its result, and a
**different-field worker re-executes the same SKU**. Verification compares a deterministic outcome projection
(engine identity, verdict status/reasons, scenario outcomes) after removing timestamps, hashes, signatures and
attestation ids. The coordinator never treats the engine output as authority.

This is a tool invocation, not model reasoning: the engine is deterministic, and the work is real (it validates a
bounded sample and produces findings/report/manifest).

## Executed mission (`artifacts/e68/agentic75-workforce.json`)

Seven SKUs, one per product bundle, across seven fields:

| SKU | Bundle / field | Engine |
|---|---|---|
| CAIN-A75-001 | code-proof | longrun_attestation |
| CAIN-A75-002 | physical-lab | lab_preflight |
| CAIN-A75-005 | swarm-multiagent | research_provenance |
| CAIN-A75-014 | memory-context | memory_authority |
| CAIN-A75-017 | identity-authority | skill_sandbox |
| CAIN-A75-018 | runtime-evidence | enterprise_governance |
| CAIN-A75-022 | commerce-payments | payment_mandate |

Result: **mission COMPLETED**, **14/14 tasks verified** (7 work + 7 re-executions), **7/7 cross-field
verifications**, evidence bundle v5 **offline VERIFIED**.

Run:

```bash
python3 scripts/evolution68/agentic75_workforce.py
# or a subset:
python3 scripts/evolution68/agentic75_workforce.py --skus CAIN-A75-001,CAIN-A75-014
```

## Honesty

- Seven of the 75 SKUs were executed in this mission. The bridge accepts any DELIVERABLE SKU; it does not claim all
  75 were run in one mission.
- A75 delivery manifests are SHA-256 integrity records, **not signatures**. The mission's v5 bundle is the signed
  record; the A75 manifest is included as an artifact and is not called an attestation.
- Engine outcomes are bounded samples, not production assessments.
- The engine runs in the coordinator's process (the worker requests it), so the worker's signature binds the
  returned outcome; it does not prove the engine ran in the worker's address space.
