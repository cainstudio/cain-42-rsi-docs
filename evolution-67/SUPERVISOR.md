# Supervisor

Implementation: `cain/aos/daemon.py`. Tests: `test_supervisor_*`.

## Detects

- expired worker leases (queue)
- dead-letter tasks
- inactive mission lease
- budget threshold (≥90%)
- provider degradation (configured, repeated failures)
- memory chain failure
- overdue milestone deadlines (graph metadata)

## Acts

`MissionSupervisor(enabled=False)` by default. Even enabled, each action needs an authorizer whose `actor` is a
non-agent identity end even then only if a callback is registered. Actions: RECLAIM_LEASE, SUSPEND_MISSION,
REQUEST_APPROVAL, NOTIFY_OPERATOR, REQUEUE_TASK, REPLACE_WORKER.

There is no deployment, purchase, policy change or credential operation in this module.

## Not implemented

- Background daemon process (library only; an operator must run `run_once`).
- Fleet-wide scan (single mission per call).
- Automatic worker replacement (proposal only).
- Notifier integration.
- Distributed leader election / fencing.

The daemon is not enabled in production and no production daemon was started.
