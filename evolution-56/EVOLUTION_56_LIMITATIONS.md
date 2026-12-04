# Evolution 56 — limitations, blockers and final grading

Status: **PRE-PRODUCTION.** Numbers are in `EVOLUTION_56_ACCEPTANCE_REPORT.md` (generated from `artifacts/evolution-56/report.json`).

## Limitations

1. **No independent verification.** The only witness is CAIN-operated; the rebuild runs on the same host. G20 is BLOCKED until an outside operator runs a witness or a rebuild.
2. **Test principals.** `human-1`/`human-2` are keys generated per run. No real person's approval exists in the authority ledger, and the kernel pins are a bootstrap (`GENESIS-BOOTSTRAP (owner review pending)`).
3. **Two confirmed weaknesses stay open on purpose**: delegation survives agent/parent revocation (`check_delegation`), and `parse_request` accepts any schema/protocol version. The patches were verified in a throwaway copy and need two human approvals (KERNEL class). Because of the second one, G21 FAILS.
4. **Frameworks not installed**: LangGraph, CrewAI, AutoGen and the OpenAI Agents SDK are absent, so adapters are SHAPE_ONLY. No Go or Rust implementation exists.
5. **Local staged deployment only.** Real processes on 127.0.0.1 running a stdlib reference payload, not the blue/green gateway. Production was not touched.
6. **Formal limits.** The authorization Z3 model is close to definitional; the model checker's universe is tiny; 6 of 9 existing TLA+ specs do not finish inside the time bound (INCONCLUSIVE); two specs have no `.cfg`. A proved model is not proved code. Correspondence and mutation tests narrow the gap without closing it.
7. **Heuristics.** Static rules and the fail-open diff review produce false positives (two triaged) and can miss subtle changes. That is why the canary exists: release v3 passed every pre-deploy check and was caught only at the canary.
8. **Coverage not measured** (`coverage.py` not installed). Fuzzing is random, not coverage-guided.
9. **PBFT live behaviour UNKNOWN.** The quorum is proved as a model and simulated in the twin; the live cluster was not probed.
10. **Triage reviewer is this session**, not an independent reviewer.
11. **Supply chain**: the CI pins carry published advisories (cryptography, starlette, certifi, pytest, requests). No SLSA level is claimed.
12. **Public API is files, not a route**: mounting it on the gateway needs the shared router block and a deploy, both owner decisions.
13. Two approval systems now coexist (E56 `ChangeAuthority` for code, `EvolutionGate` for skills).

## Final grading (A–F)

| Area | Grade | Basis |
|---|---|---|
| Formal verification | B− | 9/9 Z3 proved, 4/4 negative controls bite, model check holds, 3 TLC specs pass; 6 TLC specs inconclusive; authorization model near-definitional — `formal.py`, `tests/test_evolution56_formal.py` |
| Security invariants | B | correspondence AGREES across real capability/control-plane/federation code; kernel mutants 6/6 killed; E50 mutants 11/11 — `research.py::mutation_campaign` |
| Autonomous weakness discovery | B | 7 detectors; 3 genuine reproduced weaknesses + dependency advisories; 2 false positives triaged — `findings.json` |
| Improvement proposal quality | B | 2 patches verified in isolation, all 10 fields, nothing merged — `proposals.json`, `tests/test_evolution56_research.py` |
| Security kernel integrity | B− | pins + forbidden ops + fail-open review tested; bootstrap pins; not separately deployable — `kernel.py` |
| Proof-carrying changes | B | signed manifest + in-toto + CycloneDX + standalone verifier; tamper/swap/unapproved refused — `pcc.py`, `verify_change_manifest.py` |
| Release provenance | C+ | binding works; same-host rebuild only; no SLSA level; no transparency-log upload of releases |
| Deployment safety | B− | staging/canary/full with real processes and automatic rollback; local reference payload only |
| Rollback reliability | B− | canary auto-rollback and manual rollback tested; revoked credential stays denied — `pipeline.py` |
| Recovery capabilities | B− | 9 bounded scenarios with signed evidence; no multi-host or live-cluster recovery |
| Policy assurance | B | 10 static checks, impact analysis with history, digest-bound activation, authority-preserving optimizer — `policy.py` |
| Independent verification | D | everything is internally verified; independence correctly refused — G20 BLOCKED |
| Framework compatibility | C− | adapters SHAPE_ONLY, MCP + Node verifier TESTED_PASS, version negotiation FAILS |
| Performance overhead | B | measured p50/p95/p99; authorize path unaffected by the assurance process — `PERFORMANCE_BENCHMARKS.md` |
| Open-source completeness | B− | verifiers run offline with no CAIN imports; E56 not yet added to an open-core release |
| Production readiness | D+ | pre-production: test keys, open kernel findings, no production deploy, no independent review |

**Overall: C+ / B−** — a working, tested self-assurance loop whose most important property (autonomy never becomes self-authorization) holds in every drill; independence and production integration are missing.

## Summary

1. **Accomplished**: a continuous assurance cycle that discovers, verifies in isolation, proposes, requires digest-bound human approval, ships signed proof-carrying manifests, deploys through staging/canary with automatic rollback, recovers within bounds, simulates, and publishes a signed, selectively disclosed status that cannot claim independence it does not have.
2. **Incomplete**: independent witnesses/rebuilds, real framework runs, production deployment integration, coverage measurement, TLC model bounding.
3. **Gates**: see the acceptance report (expected: 23 PASS, G21 FAIL, G20 BLOCKED).
4. **Failed**: G21 (protocol version negotiation; fix awaiting approval).
5. **Blocked**: G20 (no non-CAIN witness).
6. **Supported claims**: internally verified assurance; agent cannot approve, sign or deploy its own change in tested scenarios; rollback does not restore revoked authority in the tested staged deployment; formal models proved as stated.
7. **Unsupported claims**: independent verification, SLSA level, reproducible builds by third parties, framework support beyond call shapes, production safety, live PBFT assurance.
8. **Top five next steps**: owner decision on the two KERNEL patches; owner genesis with real keys; E5x/E56 suites in CI; dependency upgrades; one external witness.
9. **Next evolution**: causal authority and commit-time authorization (requested as E57), which directly closes the delegation-revocation weakness found here.
