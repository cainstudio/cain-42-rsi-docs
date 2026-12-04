# E55 acceptance gates

| Gate | Status | Evidence |
|---|---|---|
| G1 baseline | PASS | baseline doc |
| G2 protocol versioned | PASS | E51 + `CAIN55/*` domains |
| G3 schemas validated | PASS | strict parsers, tests |
| G4 two language implementations | PASS | Node.js verifier (`sdk/typescript/federation_verify.mjs`) agrees on envelope/grant/Merkle: 3/3 tests |
| G5 independent local nodes | PASS | two Node instances, own keys |
| G6 two-node federation test | PASS | 10/10 tests |
| G7 each org authorizes independently | PASS | target-policy-deny test |
| G8 delegation attenuation | PASS | E51 + E53 + scope tests |
| G9 revocation at boundary | PASS | E53 boundary test; federation trust withdrawal |
| G10 no prohibited side effect | PASS in tested scope | world unchanged on deny |
| G11 evidence offline verify | PASS | envelope verifier + E52 CLI |
| G12 external implementation runs conformance | PARTIAL | second independent implementation (Node) runs its own checks; no external organization |
| G13 malicious federation tested | PASS | forged key, replay, revoked, scope |
| G14 registry records verifiable | PASS | signatures, tamper, levels |
| G15 MCPGate free | PASS | 0.1.5 archive |
| G16 real framework end-to-end | PASS (LangGraph) | `scripts/ops/langgraph_e2e.py`: ToolNode authorized EXECUTED, unauthorized DENIED, file absent |
| G17 independent verifier | PARTIAL | separate Node implementation, same operator; not a third party |
| G18 HF accurate | PASS | page labeled local |
| G19 three sites | PARTIAL | clawx redirect |
| G20 clean quickstart | PASS | 0.1.5 export |
| G21 security regression | PASS | federation + prior suites |
| G22 benchmarks | PARTIAL | E53 only; no cross-org load |
| G23 license audit | PARTIAL | engineering audit; no legal review |
| G24 claims evidenced | PASS | claims registry |
| G25 limits documented | PASS | limitations doc |

Extra evidence: durable trust/nonce store (restart keeps replay denial), 100k identities registered in 5.722 s, cross-org p50/p95/p99 = 4.06/11.19/70.20 ms, replay 100/100 denied, real LangGraph ToolNode end-to-end.

Grades: protocol architecture B+, cryptographic integrity B+, federation security B, execution
boundary B, capability security B+, evidence interoperability B, independent verifiability C+,
adapter compatibility B−, open source B+, developer experience B−, adversarial assurance B−,
scalability C (untested cross-org), reliability C, documentation B, production readiness C,
ecosystem readiness C. Overall **B−**.
