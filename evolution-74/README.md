# Evolution 74 — CAIN-2027

**A governed autonomous intelligence operating system over CAIN-42.**

Status: development branch `evolution-74`, built from E73 `9b09f1796`. No production DNS, Stripe, gateway,
customer data, public site or credential was changed. Evidence: `artifacts/e74/`; verifier:
`scripts/evolution74/verify_e74_global.py`.

## What it does

A natural-language objective becomes a typed mission contract. The contract selects Agentic 75 capabilities, produces
a hierarchical plan, forms the smallest specialist team, obtains CAIN authority, executes only through signed
single-use tickets, observes the actual result, replans on a real failure, asks a different specialist to verify, and
delivers files plus a signed evidence bundle.

```
AGENT PROPOSES -> CAIN DECIDES -> MCPGATE ENFORCES -> SYSTEM EXECUTES -> EVIDENCE REMEMBERS
NO AUTHORIZATION -> NO EXECUTION. NO VERIFICATION -> NO ACCEPTANCE.
```

## Measured

| Result | Value |
|---|---|
| Catalogued Agentic 75 capabilities | 75 |
| Importable engine packages | 75 |
| Exercised by E74 missions | 12 |
| Reference missions completed | 6/6 |
| Private held-out tasks | 20 |
| Installed-skill held-out | 1.0 (n=20, Wilson [0.8389, 1.0]) |
| Hard-transfer held-out | 0.0 (n=5) |
| Combined | 0.8 (n=25) |
| Memory A -> C | 0.0 -> 1.0 |
| Security lab | 35/35 blocked, 0 bypassed |
| Improvement | baseline 0.2 -> candidate 1.0 |
| Gates | {'BLOCKED': 4, 'FAIL': 0, 'PARTIAL': 6, 'PASS': 20} |

## Missions

| Mission | State | Tool calls | Replans |
|---|---|---|---|
| software_engineering | COMPLETED | 12 | 1 |
| research | COMPLETED | 6 | 0 |
| data_intelligence | COMPLETED | 7 | 0 |
| infrastructure_reliability | COMPLETED | 8 | 0 |
| long_horizon | COMPLETED | 0 | 0 |
| security_engineering | COMPLETED | 11 | 1 |

## Run it

```bash
python3 -m cain.aos.v74.cli capabilities
python3 -m cain.aos.v74.cli run software_engineering --bundle /tmp/e74-bundle
python3 scripts/evolution74/verify_e74_offline.py /tmp/e74-bundle --json
python3 scripts/evolution74/build_artifacts.py
python3 scripts/evolution74/build_bundle.py
```

## Boundaries

Deterministic specialists do the exact work; local models are available but are not required. The benchmark is
private and narrow. The verifier key is self-generated. No third-party audit, certification, remote model call,
customer, revenue or long-duration campaign is claimed.
