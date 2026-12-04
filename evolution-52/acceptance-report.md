# E52 acceptance gates

| Gate | Status | Evidence |
|---|---|---|
| G1 baseline | PASS | `baseline-audit.md` |
| G2 trust assumptions | PASS | `trust-model.md` |
| G3 canonical schemas | PASS | `bundle.py`, `log.py` |
| G4 witness protocol | PASS | `witness.py`, tests |
| G5 witness identity/keys | PASS | Ed25519, pinned keys |
| G6 independence model | PASS (model) / **BLOCKED (external operators)** | level 0–5, samples level 1 |
| G7 append-only log | PASS | `log.py` |
| G8 inclusion proofs | PASS | exhaustive 1..24 |
| G9 consistency proofs | PASS | exhaustive m≤n≤24 |
| G10 signed checkpoints | PASS | `verify_checkpoint` |
| G11 split-view detection | PASS | `equivocation` sample → DISPUTED |
| G12 receipts verified | PASS | library + standalone |
| G13 key revocation/rotation | PASS (revocation) / PARTIAL (rotation drill) | `revoked` sample |
| G14 offline verifier | PASS | standalone auditor |
| G15 auditor CLI without CAIN | PASS | subprocess, clean venv |
| G16 disputes preserved | PASS | append-only register |
| G17 execution observation separated | PASS | dimensions + observation conflict |
| G18 release provenance | PASS | signed release 0.1.2/0.1.3 |
| G19 privacy | PARTIAL | digest-only design; no external privacy review |
| G20 external witness deployment | **BLOCKED** | no external operator |
| G21 adversarial tests | PASS | tamper/equivocation/rollback/collusion |
| G22 HF demo | PASS | `evidence.html` |
| G23 three sites | PARTIAL | page on cainstudio/mcpgate; clawx redirect |
| G24 clean install | PASS | 0.1.3 archive |
| G25 no critical verification bypass | PASS in tested scope | tampered bundles fail |

No external witness, no third-party audit. Grades in the main report.
