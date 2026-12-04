# Commit authorization

A `CommitAuthorization` carries `token_id` (single-use), the delegation `chain`, `policy_digest`, `request_digest`,
the action and prepare node ids and `expires_at`. The fabric consumes the E57 token at prepare; the protected system
receives its own copy bound to the exact effect and re-checks at commit:

| check | PostgreSQL | Git hook | Terraform adapter |
|---|---|---|---|
| exact operation/resource | table, op, row key, column digest, DB user | ref, old, new | plan digest + environment |
| replay | token row locked FOR UPDATE, used once | used flag in BEGIN IMMEDIATE | prepared once per action + token set |
| revocation | `cain.revoked` ∩ chain at commit | revoked ∩ chain at push | graph re-check before apply |
| expiry | at commit | at push | before apply |
| policy change | policy digest at commit | — (not bound) | — (not bound) |

Races measured: `concurrent_replay_same_token` (commits per race: [1, 1, 1, 1, 1, 1, 1, 1, 1, 1]);
`commit_vs_revoke_races` (violations=0/10).
External systems without transactions (terraform) cannot be made atomic: a revocation that lands after the
pre-apply check but during `terraform apply` is not stopped.
