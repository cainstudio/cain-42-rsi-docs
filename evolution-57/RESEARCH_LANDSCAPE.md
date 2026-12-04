# Research landscape (verified 2026-11-12)

Method: GitHub REST API (license, last push, latest release, description) and arXiv export API (title, authors, date, abstract). Repository READMEs and abstracts were read as data. **No external project was installed or executed except AgentDojo.** Raw data: `artifacts/evolution-57/research-sources.json`.

## Open-source projects

| Project | License | Latest release | What it is (from its README) | Enforcement location | Maturity signal |
|---|---|---|---|---|---|
| microsoft/agent-governance-toolkit | MIT | v4.1.0 (2026-06-09), pushed 2026-11-11 | policy enforcement, agent identity, sandboxing, SRE; policy engine published upstream as `agent-control-spec` | in-process interception of tool calls/messages/delegation | large, active; ~6.5k stars (popularity ≠ security) |
| pipelab-org/pipelock | Apache-2.0 | v3.8.0 (2026-11-10) | egress firewall for HTTP/MCP/A2A/WebSocket; mediator-signed action receipts verifiable offline | network mediation (proxy) | active; receipts explicitly do not prove effects outside the boundary |
| contextforge-org/cpex | Apache-2.0 | v0.3.1 (2026-10-16) | reference monitor between agent and tools/resources/A2A; per-route pipelines with delegation, redaction, taint/IFC, CEL/Cedar | pre- and post-invocation pipeline | early (0.x) |
| opena2a-standards/agent-authorization-protocol | Apache-2.0 | none; IETF draft `draft-fane-opena2a-aap` | broker resolves grant references to scoped credentials; agent never sees the secret; conformance fixtures reject wider delegations | operator broker | draft; README states its own limits |
| sint-ai/sint-protocol | Apache-2.0 | v0.2.6 (2026-04-18) | Ed25519 capability tokens with delegation chains, T0–T3 approval tiers, physical constraints, hash-chained evidence ledger | `PolicyGateway.intercept()` before execution | early; robotics/industrial scope |
| hellocosmos/ai-security-gateway (TrapDefense) | MIT | none (0.47 preview) | gateway for HTTP/MCP with request-digest binding, nonce replay protection, one-time approvals | Envoy-based proxy | preview; broker marked experimental |
| Data443/vaikora-guard-mcp | MIT | none | MCP server façade over a policy gateway; ALLOW/ALLOW_LOG/CONSTRAIN/BLOCK; fail-closed option | advisory: the agent *consults* it | small (0 stars); depends on agent cooperation |
| cedar-policy/cedar | Apache-2.0 | CLI v4.14.1 (2026-11-02) | policy language + analysis | PDP | mature |
| open-policy-agent/opa | Apache-2.0 | v1.22.4 (2026-11-12) | general policy engine (Rego) | PDP | mature |
| eclipse-biscuit/biscuit | Apache-2.0 | v3.3 (2024-12-17) | offline-attenuable capability tokens with Datalog checks | token verification | stable spec |
| spiffe/spire | Apache-2.0 | v1.16.0 (2026-11-05) | workload identity | identity issuance | mature (CNCF) |
| openid/authzen | (no SPDX) | — | Authorization API 1.0: approved OpenID **Final** Specification, January 2026 | PDP↔PEP API | final |
| modelcontextprotocol | NOASSERTION | spec 2026-07-28 | MCP specification | — | active spec |
| a2aproject/A2A | Apache-2.0 | v1.0.1 (2026-05-28) | Agent2Agent protocol | — | 1.x |

## Papers (arXiv; authors abbreviated — full lists in research-sources.json)

| Paper | Date | Problem → contribution (from the abstract) | Relevance |
|---|---|---|---|
| Santos-Grueiro, *Temporary Authority, Permanent Effects: Commit-Time Authorization for LLM Agents* (2607.10487) | 2026-07-11 | approvals that no longer cover the committed effect; 17 fixed advisories in 3 products; proposes commit-time authorization requiring a current justification for the exact effect | direct basis for E57 commit boundary |
| Salas, *Authority at Commit Time: Reject-and-Rerun Semantics* (2609.31490) | 2026-09-25 | agents as proposal producers; admission compares declared dependencies with current state, reserves an idempotent effect or rejects for rerun | matches our reject-at-commit + idempotency |
| Shu, *Boundary-State Control … Commit-Time Consistency under State Drift* (2609.37475) | 2026-09-26 | single-use commit authorization bound to the exact action and a projection of authorization state; evaluated on AgentDojo episodes | closest to our token design |
| Zhu, Wang, *Cross-Interface Authorization for AI Computer-Use Agents* (2610.41397) | 2026-10-30 | route-bound prepare tickets; re-verify route, effect, grant and state at commit | bypass via alternate routes (E58 topic) |
| Kabbinamakki Suresh, Gao, *AgentCap* (2611.00729) | 2026-10-31 | capability tokens via an MCP wrapper, session-bound parent-child delegation with attenuating budget/lifetime, provenance of sensitive arguments | same attenuation idea; we add task-wide state + commit txn |
| Dantuluri, Sundi, *Delegation Without Trust* (2609.00267) | 2026-08-31 | untrusted-model assumption; 4 adversaries (confused deputy, token theft/replay, injection escalation, compromised sub-agent); 8 requirements | used as our threat checklist |
| Surapani et al., *Authorization Architectures for Tool-Using AI Agents* (2609.15906) | 2026-09-14 | review; principal hierarchy; traceable, bounded, contestable | framing |
| Llambí-Morillas, Fernández-Fernández, *Cryptographically verifiable authorization …* (2607.21325) | 2026-07-23 | relation binding principal, request, context, policy satisfaction; ZK proof of concept | selective disclosure is future work for us |
| Dalugoda, *HDP: Human Delegation Provenance* (2604.04522) | 2026-04-06 | signed append-only hop chain verifiable offline with the issuer key | similar to our delegation chain |
| Ibrahim, Li, *Overlaying Governance* (2606.03518) | 2026-06-02 | compositional authorization for recursive delegation and scope | conceptual alignment |
| Delattre et al., *CAGE* (2607.29190) | 2026-07-31 | certifying authorization under typed-return binding errors | not implemented |
| Costa, Köpf, Kolluri et al., *Securing AI Agents with Information-Flow Control* (FIDES, 2505.23643) | 2025-05-29 | planner with confidentiality/integrity labels, deterministic enforcement | basis of our label lattice |
| Debenedetti et al., *Defeating Prompt Injections by Design* (CaMeL, 2503.18813) | 2025-03-24 | separate control and data flow; capabilities on data | our "untrusted content cannot add authority" rule is weaker than CaMeL's |
| Zverev, Kim, Trampert et al., *SPIDES* (2610.24277) | 2026-10-16 | IFC for browser agents | not implemented |
| Lilienthal, Hong, *Mind the Gap: TOCTOU in LLM agents* (2508.17155) | 2025-08-23 | first study of TOCTOU in agents | motivates G11 |
| Debenedetti et al., *AgentDojo* (2406.13352) | 2024-06-19 | extensible environment, 97 realistic tasks (abstract) | **run** (no-LLM replay) |
| Zhan et al., *InjecAgent* (2403.02691) | 2024-03-05 | 1,054 IPI cases | not run (needs LLM) |
| Zhang et al., *Agent Security Bench* (2410.02644) | 2024-10-03 | 10 scenarios, 400+ tools, 27 attacks/defenses | not run (needs LLM) |

**Not located** under the given titles: "Bounded Agents: Delegation Security for Multi-Agent AI Systems" and "Authorization Assurance for Tool-Using LLM Agents". They are not cited.

## Standards status
AuthZEN Authorization API 1.0 is final (OpenID, January 2026). MCP spec tag 2026-07-28; A2A 1.0.1; OAuth 2.0 Token Exchange is RFC 8693; SPIFFE/SPIRE 1.16; Cedar 4.14; OPA 1.22; Biscuit 3.3; Sigstore/in-toto/SLSA as in E56. OpenID agent-identity work and the AAP IETF draft are drafts, not adopted standards.
