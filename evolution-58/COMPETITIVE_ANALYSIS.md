# Competitive analysis (E58)

Grounded in repository metadata and public docs only; no competitor was run here, so no superiority claim is made.

| project | what it governs | where it enforces | relation to E58 |
|---|---|---|---|
| OPA / Cedar / OpenFGA | policy / authorization decisions | caller's process (decision only) | decision engines; E58 is about the *commit* boundary after a decision |
| agentgateway / ContextForge CPEX | agent and MCP traffic | gateway / proxy | request-time; E58 re-checks authority when the effect commits |
| Microsoft Agent Governance Toolkit | agent policy and runtime guardrails | in-process / middleware | not verified here which boundary it enforces at |
| SPIFFE/SPIRE | workload identity | identity issuance | complementary (identity for adapters); not integrated |
| Sigstore cosign / in-toto | artifact signing / supply-chain layout | verifier | E58 git adapter binds digests but does NOT verify cosign/in-toto yet (G16) |

Where E58 is **different** (not "better"): authorization is re-validated *inside the protected system's own commit*
(PostgreSQL deferred trigger, git pre-receive) and is single-use per approved action node.
Where it is **weaker**: no cloud provider adapter, no Kubernetes admission control, no Sigstore/in-toto verification,
one host, CAIN-operated observer, no external review.
