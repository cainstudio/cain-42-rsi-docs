# Evolution 78 — Architecture and Implementation

## Collective intelligence layer (`cain/cain2027/e78/`)
- `collective.py` — 15 organizations, 49 signed specialists, smallest-sufficient teams,
  conflict escalation, shared mission state, real 1–16 thread benchmarks.
- `research.py` — 100 real experiments, primary/replication data, confidence intervals,
  AES-256-GCM research memory, governed collective-memory bridge.
- `improvement.py` — held-out evaluation, regression, adversarial checks, negative-transfer guard,
  rollback, mandatory human approval.
- `memory_bench.py` — MemoryCraft loader, BM25 evidence retrieval, explicit metric invalidity.
- `distributed.py` — worker leases, signed remote task, checkpoint replication.
- `governance.py` — 10-level kill switch.
- `clawx.py` — 15 authenticated local views.
- `collective_evidence.py` — 20-field Ed25519 package.

## Last-mile layer (`cain/cain2027/e78_lastmile/`)
- Cross-host signed grant/ticket, replay refusal and partition drill.
- Anthropic discovery and inference attempt; `BLOCKED_BILLING` with 0 verified tasks.
- Pinned Ed25519 trust anchor (local; out-of-band publication not performed).
- One-hour wall-clock campaign with 59 checkpoints.

## Commands
```bash
python3 scripts/evolution78/fetch_memorycraft.py --out-dir /tmp --with-sample
python3 scripts/evolution78/build_e78_all.py --skip-e77-tests
python3 scripts/evolution78/verify_e78_offline.py artifacts/e78/collective
python3 scripts/evolution78_lastmile/verify_e78_offline.py artifacts/e78/bundle \
  --pinned-fingerprint 36646c89b6ecfa957bd1397f6e8a42dbe04b777cdfb8103581b6bca5695533c5
```

## Measured facts
- 15 organizations; 49 signed specialists.
- 1/2/4/8/16 threads; best 83.91 verified tasks/s at 4 threads.
- 100 experiments; 100 reproduced.
- LoCoMo Recall@5 0.452474; MRR 0.342025.
- 1-hour campaign: 3,600.043 s; 3,578 verified; 0 failures.
- Cross-host task PASS; partition blocked/recovered; replay refused.
- Cloud 6 attempts, 0 verified, billing block.
- 10/10 kill levels; 15/15 ClawX views.
- Evidence: 17/17 collective; 40/41 last-mile (Rekor missing).
