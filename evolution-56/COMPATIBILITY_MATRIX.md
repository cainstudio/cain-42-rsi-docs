# Compatibility matrix

_Generated from `artifacts/evolution-56/report.json` (run started 2026-11-12T18:34:04Z, git `b6cfd0c4e9`, 536.9 s). Re-generate: `python3 -m cain.assurance.e56.cli cycle && python3 scripts/evolution56/build_reports.py`._

| Integration | Kind | Status | Detail |
|---|---|---|---|
| openclaw | agent framework | SHAPE_ONLY | adapter tested on the framework's documented call shape; framework not executed |
| langgraph | agent framework | SHAPE_ONLY | adapter tested on the framework's documented call shape; framework not executed; E55 recorded a live run as PASS (not re-run: package not installed here) |
| crewai | agent framework | SHAPE_ONLY | adapter tested on the framework's documented call shape; framework not executed |
| autogen | agent framework | SHAPE_ONLY | adapter tested on the framework's documented call shape; framework not executed |
| openai | agent framework | SHAPE_ONLY | adapter tested on the framework's documented call shape; framework not executed |
| anthropic | agent framework | SHAPE_ONLY | adapter tested on the framework's documented call shape; framework not executed |
| TypeScript/Node verifier | language | TESTED_PASS | {"errors": 0, "failures": 0, "passed": 3} |
| Python | language | TESTED_PASS | "every E56 check runs in CPython 3.14.4" |
| Go | language | NOT_TESTED | "go toolchain present; no E56 Go implementation of the protocol exists, so none is claimed" |
| Rust | language | NOT_TESTED | "cargo toolchain present; no E56 Rust implementation of the protocol exists, so none is claimed" |
| MCP (MCPGate boundary cain/mcp_proxy.py) | protocol | TESTED_PASS | {"errors": 0, "failures": 0, "passed": 16, "seconds": 5.82} |
| protocol version negotiation (upgrade/downgrade) | protocol | TESTED_PASS | [{"result": "ACCEPTED", "schema": "cain.governance.request.v1"}, {"error": "UNSUPPORTED_SCHEMA_VERSION:cain.governance.request.v2", "result": "REFUSED", "schema |

Status meanings: TESTED_PASS = exercised end-to-end in this run; SHAPE_ONLY = CAIN's adapter tested on the framework's documented call shape, the framework itself not installed or executed; TESTED_FAIL = exercised and failed; NOT_TESTED = no implementation or no test.

No framework is claimed as supported on the strength of a generic adapter. LangGraph, CrewAI, AutoGen and the OpenAI Agents SDK are not installed on this host; E55's LangGraph live run is recorded but was not re-run.

Migration guidance: once the `schema-version` KERNEL proposal is approved, requests that send a `schema` other than `cain.governance.request.v1` or a `protocol` other than `cain.governance.v1` are refused with `UNSUPPORTED_SCHEMA_VERSION` / `UNSUPPORTED_PROTOCOL_VERSION`. Adapters in this repository already send v1.
