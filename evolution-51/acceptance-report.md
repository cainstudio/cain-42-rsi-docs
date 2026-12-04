# E51 acceptance gates

| Gate | Status | Evidence |
|---|---|---|
| G1 baseline | PASS | `baseline-audit.md` |
| G2 protocol | PASS | `protocol.py`, strict-validation tests |
| G3 identity/authority | PASS | `runtime.py`, delegation/revocation tests |
| G4 adapter contract | PASS | `adapter.py`, six implementations |
| G5 OpenClaw | PARTIAL | 13/13 contract cases; live framework NOT TESTED |
| G6 LangGraph | PARTIAL | 13/13; live NOT TESTED |
| G7 CrewAI | PARTIAL | 13/13; live NOT TESTED |
| G8 AutoGen | PARTIAL | 13/13; live NOT TESTED |
| G9 OpenAI | PARTIAL | 13/13; live provider NOT TESTED, no credentials |
| G10 Anthropic | PARTIAL | 13/13; live provider NOT TESTED, no credentials |
| G11 MCPGate enforcement | PASS for the governed path | capability verify+consume; bypass measured |
| G12 approval binding | PASS | digest + single-use tests |
| G13 async/streaming | BLOCKED | declared unsupported; not implemented |
| G14 cross-framework consistency | PASS | `demo.py`, 12 rows identical |
| G15 independent side effects | PASS | E50 oracle |
| G16 evidence verification | PASS for execution records | signed bundle from E50 |
| G17 open-source quickstart | PASS | 0.1.2 archive, clean venv |
| G18 Hugging Face | PARTIAL | governance page uploaded; framework demos local |
| G19 three websites | PARTIAL | governance page on cainstudio/mcpgate; clawx redirect |
| G20 security/supply chain | PASS | release assurance, 0 high secrets |
| G21 no critical bypass in tested scope | PASS | 0/33 E50 in-scope successes; native bypass documented |
| G22 unsupported documented | PASS | `security-limitations.md` |

No gate is marked PASS on documentation alone.
