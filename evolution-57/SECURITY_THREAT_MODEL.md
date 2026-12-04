# Security threat model (E57)

Adversaries (after *Delegation Without Trust*): fully prompt-injected agent, compromised sub-agent, stolen token/delegation, confused deputy, malicious adapter, evidence forger, slow/delayed agent racing revocation.

| Threat | Control | Evidence |
|---|---|---|
| sub-agent exceeds its parent | per-hop attenuation re-verified at every use and commit; shared budget | depth tests, budget race |
| new identity to escape restrictions | agents only from pinned principals; authority only via delegation; task-bound state | lab scenarios |
| stolen delegation used by another agent | ACTION must be signed by the delegate | lab |
| replay | single-use token consumed inside the commit transaction | lab, thread races |
| TOCTOU (revocation, approval expiry/withdrawal, policy change, resource change, value swap) | full revalidation in the effect's transaction; CAS on version | commit tests |
| combination / aggregation / exfiltration split across agents | task-wide trajectory + flow state | lab |
| injected content steering high-risk actions | provenance tag forces approval; content never creates authority | lab |
| forged or tampered evidence | hash-linked signed nodes; 2 verifiers; pinned roots | tamper tests |

Trusted components: the decision-service key, the boundary key, the SQLite store and the host running them, the principals' keys, the integration that declares reads/sinks/provenance honestly.

**Bypass:** anything that can write the protected resource without going through `engine.commit` is not governed. The AgentDojo harness and the lab enforce at the tool wrapper; a real deployment must make the boundary the only write path (MCPGate / database adapter — E58). Out of scope: host compromise, key theft from the host, side channels, model-level defenses.
