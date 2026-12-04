# Evolution 57 — acceptance report

_Generated from `artifacts/evolution-57/report.json` (run 2026-11-12T18:43:03Z, git `2ed3038756`, 89.0 s). Re-generate: `python3 -m cain.causal_authority.run && python3 scripts/evolution57/build_reports.py`._

Gates: **23 PASS, 1 FAIL, 1 BLOCKED** of 25. Status: **PRE-PRODUCTION**.

| Gate | Title | Status | Evidence |
|---|---|---|---|
| G1 | Forensic baseline | **PASS** | probes: {"e7_concurrent_single_use": false, "e56_controlplane_delegation_after_revocation": false, "e56_protocol_schema_version": false} |
| G2 | Research landscape with verifiable sources | **PASS** | sources verified via GitHub API / arXiv API, recorded in research-sources.json |
| G3 | Architecture compared against research | **PASS** | README/abstract-level comparison; no external project was executed |
| G4 | Causal authority graph implemented | **PASS** | signed hash-linked DAG, verify_graph |
| G5 | Lineage survives multi-agent delegation | **PASS** | lineage verified to the principal at depth 2/4/8/16 |
| G6 | Trajectory-wide authorization | **PASS** | task-wide state |
| G7 | Prohibited combinations detected | **PASS** | split across agents |
| G8 | Delegation cannot increase authority | **PASS** | max money ratio 1.0; budget race held=True |
| G9 | Information-flow controls tested | **PASS** | IFC |
| G10 | Commit-time authorization at a real test boundary | **PASS** | real SQLite transactional test boundary (BEGIN IMMEDIATE); external services via prepare/observe/compensate |
| G11 | TOCTOU attacks tested | **PASS** | 30 thread races; E7 monitor double-executes 0/20 |
| G12 | Revocation propagates through the graph | **PASS** | graph descendants + store-level ordering; replica propagation SIMULATED |
| G13 | Effect-level evidence generated | **PASS** | EFFECT + OBSERVATION nodes |
| G14 | Evidence independently verifiable | **PASS** | standalone Python verifier + separate Node implementation; observer is CAIN-operated (not an independent party) |
| G15 | Evidence tampering detected | **PASS** | both verifiers |
| G16 | Formal models verify invariants | **PASS** | Z3 7/7, controls 4/4, MC 2508 states |
| G17 | Implementation tests validate models | **PASS** | 120 traces |
| G18 | Public benchmarks run reproducibly | **PASS** | AgentDojo v1.2.2 replay (949 pairs, no LLM, oracle policy); InjecAgent and ASB need LLM inference -> not run |
| G19 | CAIN adversarial benchmarks reproducible | **PASS** | 19 scenarios, seeded, identical on re-run |
| G20 | Comparative testing | **FAIL** | compared with a no-governance baseline and the in-repo E7 monitor only; no external implementation was run |
| G21 | SDK works without paid infrastructure | **PASS** | fresh venv: ['cffi', 'cryptography', 'pip', 'pycparser'] |
| G22 | Hugging Face demo reproducible | **BLOCKED** | publishing to the Hugging Face Space needs the owner's credentials; the demo script is in the repo |
| G23 | Existing functionality intact | **PASS** | ============================= 137 passed in 59.86s ============================= |
| G24 | Public claims match evidence | **PASS** | 24 docs scanned; hits [] |
| G25 | Limitations documented | **PASS** | limitations doc |

Regression: ============================= 137 passed in 59.86s =============================. Clean environment: PASS (['cffi', 'cryptography', 'pip', 'pycparser']). Demo: PASS.
Node verifier: {"genuine": true, "tampered_rejected": true}.
Grades and remaining work: `EVOLUTION_57_LIMITATIONS.md`.
