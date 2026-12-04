# Governance of the governance system

Code: `cain/assurance/e56/authority.py`. Ledger: SQLite, SHA-256 hash-chained, re-verified on load (a tampered ledger refuses to open: `AUTHORITY_LEDGER_TAMPERED`).

Roles: DISCOVER, PROPOSE, PATCH, TEST, APPROVE, APPROVE_SECURITY, APPROVE_KERNEL, SIGN, DEPLOY, REVERT, KERNEL_MODIFY, GRANT.

| Change class | Approvals | Signer | Deployer |
|---|---|---|---|
| STANDARD | 1 human with APPROVE, ≠ proposer | holder of SIGN, ≠ proposer | holder of DEPLOY |
| SECURITY (`cain/`, `keystone/`, `auditor-kit/`…) | 1 human with APPROVE_SECURITY | human, ≠ proposer | human, ≠ proposer |
| KERNEL (kernel files, pins, empty path list) | 2 distinct humans with APPROVE_KERNEL | human, ≠ proposer | human, ≠ proposer |
| Authority model (register principal, grant role) | 2 distinct humans with GRANT; nobody grants to themselves | — | — |

Structural rules no grant can override: AGENT and SERVICE principals cannot hold APPROVE*, SIGN, DEPLOY, KERNEL_MODIFY or GRANT. A SERVICE may hold REVERT (automatic rollback), and a revert never re-grants authority. Genesis registers the first humans in one step, needs at least two GRANT holders, and closes forever once any principal exists.

Approvals are Ed25519 signatures over `{change_digest, class, decision, approver, expires_at}`: a signature for one digest cannot be reused for another, and expired approvals do not count.

The drills run every cycle (`pipeline.authority_drills`): self-approval, self-grant, AGENT granted DEPLOY by two humans, single-signature grant, seven forbidden operations, signing with one of two required approvals, approval over a different digest, expired approval, deploy before signature, engine deploy — all must be REFUSED, and the control path (two approvals, human signer, human deployer) must be ALLOWED.

The humans in the drills are **test principals** with keys generated per run. A real installation must run genesis with the owner's own keys; until then no real person's approval exists in this system.
