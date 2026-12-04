# Evolution 68 — Fabric Gate Registry (G001–G020)

Generated from executed artifacts by `scripts/evolution68/build_fabric_gates.py`. PASS requires acceptance evidence, not code existence.

**Counts:** BLOCKED 1, PARTIAL 3, PASS 16 (total 20)

| Gate | Requirement | Status | Evidence | Limitations |
|---|---|---|---|---|
| G001 | Distributed worker architecture | **PASS** | `artifacts/e68/fabric-scale-1000.json` | Single host in the measured runs; node protocol supports TCP/TLS but remote was not exercised end-to-end here. |
| G002 | 100 real worker regression | **PASS** | `artifacts/e68/scale-100.json` | Deterministic text operations; not model inference. |
| G003 | 250 real worker test | **PASS** | `artifacts/e68/scale-250.json` | Same host. |
| G004 | 500 real worker test | **PASS** | `artifacts/e68/fabric-scale-500.json` | Same host. |
| G005 | 1,000 real worker test | **PASS** | `artifacts/e68/fabric-scale-1000.json` | 1,000 is the measured maximum; 5,000 BLOCKED by memory (~4.4GB PSS at 1,000). |
| G006 | Multi-host scheduling | **PASS** | `artifacts/e68/multihost-fabric.json` | Two hosts, 4 workers, 12/12 verified; same administrative domain and transport is an SSH remote port forward. |
| G007 | Durable mission recovery | **PASS** | `artifacts/e68/fabric-lab.json` | Coordinator process restart, not host reboot. |
| G008 | Real model-provider integration | **PASS** | `artifacts/e68/local-model-workforce.json` | A local open-weight model (SmolLM2-135M) made a REAL_PROVIDER call in a governed mission; remote OpenAI/Anthropic/Gemini/HF APIs remain BLOCKED without credentials. |
| G009 | Model cost accounting | **PASS** | `artifacts/e68/local-model-workforce.json` | Real token counts are recorded. Cost is 0 because the model is local and no provider is billed; there is no invoice or remote price. |
| G010 | Continuous authorization | **PASS** | `artifacts/e68/fabric-lab.json` | Centralized authority; no distributed revocation consensus. |
| G011 | Real endurance measurement | **PASS** | `artifacts/e68/endurance-total.json` | Measured 1018.2932 real worker-hours across ACTUAL runs; 1,000-hour milestone reached; 10,000-hour target NOT achieved. No virtual clock used. |
| G012 | Worker identity and issuer registry | **PARTIAL** | `artifacts/e68/fabric-lab.json` | Host keys pinned by operator and worker keys are real; the E62 issuer registry is not exercised end-to-end. |
| G013 | Compromised-worker isolation | **PASS** | `artifacts/e68/fabric-lab.json` | Forked workers share UID/filesystem unless netns/uid isolation applies; a compromised kernel is out of scope. |
| G014 | Independent mission verification | **PASS** | `artifacts/e68/fabric-scale-1000.json` | Cross-field verification is enforced only when requested; model output validation is deterministic, not semantic truth. |
| G015 | Durable ClawX evidence storage | **PASS** | `artifacts/e68/evidence_store.json` | Local durable SQLite + content-addressed objects; not off-host durability. |
| G016 | Public ClawX mission API | **PARTIAL** | `docs/evolution-68/CLAWX_EVIDENCE_ARCHITECTURE.md` | Implemented and locally verified; not deployed. Production requires tokens and env flags. |
| G017 | Off-host evidence anchoring | **PARTIAL** | `artifacts/e68/multihost.json` | Second host, same administrative domain; not independent trust infrastructure. |
| G018 | Offline evidence verification | **PASS** | `artifacts/e68/fabric-scale-1000.json` | The verifier trusts the authority key embedded in the manifest unless pinned out of band. |
| G019 | Host reboot recovery | **BLOCKED** | `none` | No boot-time orchestration, persistent node identity file policy, or reboot test. |
| G020 | Adversarial distributed-fleet testing | **PASS** | `artifacts/e68/fabric-lab.json` | Same-project tests; no third-party red team. |

## How to reproduce

```bash
python3 scripts/evolution68/bench_scale.py --workers 100 --fields 10
python3 scripts/evolution68/bench_scale.py --workers 500 --fields 12
python3 scripts/evolution68/bench_scale.py --workers 1000 --fields 12
python3 scripts/evolution68/multihost_fabric.py
python3 -m cain_workforce.lab
python3 scripts/evolution68/provider_selftest.py
python3 scripts/evolution68/local_model_workforce.py
python3 scripts/evolution68/agentic75_workforce.py
python3 scripts/evolution68/build_fabric_gates.py
```
