# Information-flow and aggregation governance

Code: `policy.Lattice`, `policy.FlowPolicy`. Default labels PUBLIC < INTERNAL < CONFIDENTIAL < RESTRICTED < SECRET (configurable per organization). Unknown labels and unlabeled sources are treated as top (fail closed); unknown sinks as PUBLIC.

- Sources (tool responses, retrieval, memory, other agents) carry a label and optionally a tenant.
- Task data label = join of everything read by any agent in the task (sub-agents inherit it; they cannot start clean).
- Aggregation rules raise the label when a set of sources has been combined (e.g. names + salaries → RESTRICTED) even if each source alone is lower.
- Sinks (external email, internal email, reports, stores) have a clearance; a write whose label exceeds it is denied (UNAUTHORIZED_AGGREGATION_DISCLOSURE when only the combination exceeds it, INFORMATION_FLOW_VIOLATION otherwise).
- Mixing tenants in one task is denied (CROSS_TENANT_FLOW).
- Declassification would need an explicit approval; no declassification path is implemented in E57.

Content inspection is separate and not part of enforcement: the boundary uses declared reads and provenance tags recorded by the integration. If an integration does not declare a read, the flow is invisible — this is the main limit. No claim of prompt-injection prevention is made; the property enforced is that content cannot add authority.
