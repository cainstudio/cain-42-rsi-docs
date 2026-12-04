# Acceptance Criteria

Machine registry: `artifacts/e68/gate_results.json` (G001–G050).

## Required gates

| Gate | Requirement | Expected evidence |
|---|---|---|
| G001 | Distributed worker architecture | fleet + protocol tests |
| G002 | 100 real worker regression | E67 benchmark |
| G003 | 250 real workers | scale record |
| G004 | 500 real workers | scale record |
| G005 | 1,000 real workers | scale record |
| G006 | Multi-host scheduling | remote worker record |
| G007 | Durable mission recovery | E64/E65 tests |
| G008 | Real model provider | BLOCKED if no credentials |
| G009 | Model cost accounting | BLOCKED without provider |
| G010 | Continuous authorization | grant/authority tests |
| G011 | Real endurance measurement | endurance record |
| G012 | Worker identity/issuer | PARTIAL without real registry |
| G013 | Compromised-worker isolation | bwrap + lab |
| G014 | Independent verification | mission verification records |
| G015 | Durable ClawX evidence storage | store tests/record |
| G016 | Public ClawX API | local demo flag; PARTIAL production |
| G017 | Off-host anchoring | SSH host; PARTIAL independence |
| G018 | Offline verification | v4 verifier |
| G019 | Host reboot recovery | BLOCKED |
| G020 | Adversarial fleet testing | lab68 |

PASS requires executed evidence, not documentation. PARTIAL/BLOCKED reasons are in the registry.

## Fabric extension acceptance (2026-11-13)

| Criterion | Result |
|---|---|
| Real worker processes at 100/250/500/1,000 | PASS — measured, 0 mission failures |
| Per-operation authorization and replay refusal | PASS — lab + tests |
| Independent different-field verification | PASS — 100/100 demo; 120/120 text mission; 7/7 A75 |
| Durable mission recovery (coordinator restart) | PASS — lab A13 |
| Real model-provider call | PASS — local SmolLM2-135M (REAL_PROVIDER); remote APIs BLOCKED |
| Multi-host scheduling | PASS — 2 hosts, 4 workers, 12/12 verified (same admin domain) |
| Durable ClawX evidence storage | PASS — local; not off-host |
| Public ClawX deployment | PARTIAL — implemented, locally verified, not deployed |
| Offline evidence verification | PASS — v5 bundles + browser verifier |
| Host reboot recovery | BLOCKED |
| Adversarial fleet testing | PASS — 20/20 fabric + 171 E67/E68 scenarios |
| Real 1,000/10,000 worker-hours | target; only claimed if `endurance-total.json` says so |
