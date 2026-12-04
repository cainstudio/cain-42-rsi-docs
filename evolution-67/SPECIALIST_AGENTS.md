# Specialist Agents

Implementation: `childauth.py`, `fleet.py`, `workers.py`, `reference_missions67.py`.

## Roles and contracts

Specialists are defined by a role, a signed grant and a task contract:

- role (analyst, engineer, reviewer, verifier, coordinator, …);
- objective and task id;
- inputs (parameters supplied by the parent);
- allowed capabilities and side-effect classes;
- operation budget, expiry, depth;
- completion criteria (artifact + evidence);
- verification requirement (tier).

## Assignment

The parent chooses a worker by capability and availability. `role` is descriptive; the binding constraint is the
grant. A model's claimed capability is **not** trusted: only operations the grant permits are accepted, and
`worker_tasks` is an allowlist.

## Real reference roles

| Mission | Worker role | Operation |
|---|---|---|
| repo analysis | analyst | `scan_text` |
| data analysis | analyst | `summarize_csv` |
| code fix | engineer | `write_artifact`, reference test run by parent |

## Independent verification

The verifier is a distinct identity, not the producing worker. The parent recomputes the expected result for
deterministic tasks (findings, statistics) and compares digests; for the code fix it runs a reference test the
worker did not write.

## Not implemented

- Model-driven specialist reasoning (no real provider).
- Skill-based routing using measured model performance.
- Cross-host workers.
- Per-worker memory isolation.
- Reputation/trust scoring (and it would never grant authority).
