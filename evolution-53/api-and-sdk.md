# API and SDK

The control plane is a Python library (`cain.controlplane.store.ControlPlane`) with an authenticated
actor model. There is no HTTP router for it in this cycle; that is a documented gap, not a claimed
feature.

Core calls: `create_org`, `authenticate`, `issue_token`, `create_fleet`, `enroll_agent`,
`bulk_enroll`, `transition`, `list_agents`, `set_policy`, `effective_policy`, `delegate`,
`check_delegation`, `require_approval`, `approve`, `revoke`, `bulk_suspend`, `audit_valid`.
