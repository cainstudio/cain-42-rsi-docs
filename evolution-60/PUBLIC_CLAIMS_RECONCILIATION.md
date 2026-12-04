# Public claims reconciliation

_Generated 2026-11-13T02:59:55Z from the implementation in this repository. Tests: `python3 -m pytest -q tests/test_evolution60_commit.py tests/test_evolution60_live.py tests/test_causal_authority_product.py tests/test_evolution57_causal.py` (run in `/root/e60-venv`, which has `psycopg`)._

| public claim | finding | required wording / action |
|---|---|---|
| Four validators, 3-of-4 quorum | true, but all four are vendor-operated Vultr hosts under one administrative account (`deploy/multi-region/*`, `cain-mr-02`) | say "vendor-operated quorum; geographic separation, not independent failure domains; no external validator" |
| Signed proof chain | proves integrity/provenance of the record, not the truth of every measurement or external effect | add the distinction wherever the chain is described |
| "Newest 200 decisions" | the API already supports cursor paging (`/fabric/decisions?cursor=`); a stale hidden note and dashboard copy said older history was unavailable | correct the UI copy; keep the paging test |
| "75 of 75 live" | 75 are DELIVERABLE and 70 have a public try-it; depth/test count varies by SKU | say "75 deliverable SKUs; 70 public try-it; per-product tests and limits apply; breadth is not equal depth" |
| Hugging Face workflows | the Space calls live routes, but independent reproducibility is not established from the landing page | add a reproducibility table and an explicit "not independently reproduced" statement |
| Physical AI | E59 lab is SIMULATION; PX4 is SITL; no hardware | keep BLOCKED for hardware and HIL; no production safety claim |
| Hosted MCPGate enforcement | `call_service` is gated live (interceptor + E8 single-use commit, unauthenticated call denied); other tools are not | say exactly that; do not claim all hosted customer calls |

This document is the reconciliation record. Do not overwrite it with a stronger claim than the evidence supports.
