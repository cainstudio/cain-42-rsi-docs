# Distributed Execution

One real governed task on the non-production replica `root@45.76.169.191`.

- Coordinator issued an Ed25519 grant and a single-use ticket bound to `run_test` and a parameter digest.
- The remote worker verified the grant and ticket, checked mission/operation/params, ran the test, and signed its result.
- The coordinator verified the worker signature and independently recomputed the test.
- Result: `True`, signature valid `True`, local recompute `True`, 2.415 s.

This is one task, not a distributed mission or a multi-day campaign.
