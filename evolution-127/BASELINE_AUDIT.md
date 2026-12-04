# E127 Phase 0 — Forensic Baseline

**Date:** 2026-11-21 · **Entity:** FIRME AI CORPORATION · **System:** CAIN-42
**Baseline commit:** `b9b722b20` · **E126.b evidence source:** `dcd94d08b`
**AGI status:** **NOT ESTABLISHED**

## 1. Verified baseline

| Item | Result |
|---|---|
| E126.b bundle verifier | **57/57 PASS** |
| E126.a bundle verifier | **140/140 PASS** |
| E126 bundle verifier | **66/66 PASS** |
| E126.b + E126 + E126.a tests | **25 passed** |
| E126.b registry | 30 records (15 PASS / 7 PARTIAL / 7 FAIL / 1 INTERIM) |
| Public pages | E126.b strips on three local homepages |
| Live deployment / Hugging Face | **NOT PERFORMED / NOT VERIFIED** |

## 2. Existing services inspected

Running host services include `cain-platform-gateway`, `cain-accounts`, `cain-billing`,
`cain-adversarial-worker`, `cain-etcd`, `cain-marketplace`, E124 mission/publish daemons, and local
Traefik/docker listeners. These are existing production services; E127 did not restart or weaken
them.

Existing agent assets:

- `cain_vagi/` has **12 deterministic desk rule engines** (accounting, insurance, freight, etc.).
  They are **not** language-model agents and are not a 100-agent research workforce.
- `cain_workforce/` contains governed workforce and evidence components, but no persistent
  100-identity research registry, durable research task queue, or public research event stream.
- E126.b has real experiment evidence but is a batch run, not a continuous laboratory.

## 3. What did not exist

- 100 persistent research identities with roles, queues and states.
- A durable mission/task manager with leases, retries, dead-letter and restart recovery.
- Real worker processes with per-identity execution records.
- A hash-chained public event stream and read-only research API.
- Public live-lab metrics with definitions and provenance.
- A continuously operating 24/7 research loop.

## 4. Compute, cost and quotas

- 8 vCPU class host, no GPU, no paid model/API credentials used.
- Measured E127 run: **177.87 s**, **60 tasks**, **7 missions**, **144 events**, **peak 5 online
  workers**, **$0.00 paid model spend**. Host cost is **not priced**.
- No 24/7, 24-hour, 7-day or 30-day uptime is claimed. The run is a measured local campaign.

## 5. Scientific baseline carried forward

- E126.b continual learning: **0.6667 vs 0.5556**, p=0.00049 (PASS vs no-memory; ties retrieval).
- E126.b causal active: FAIL paired test (25/25/30).
- E126.b novel environment: PARTIAL (0.895 vs retrieval 0.860, p=0.210).
- E126.b metacognition: Brier 0.0926 / ECE 0.0082.
- E126.b transfer: PASS (+12.5 applied, 0 false accepts).
- Adaptation retention: FAIL (control 0.375 → 0.0).
- External benchmarks and external review: BLOCKED.

## 6. E127 scope

E127 builds the **laboratory infrastructure** and uses it to rerun/audit real E126.b evidence. It
does not claim a new intelligence capability from infrastructure alone. The 100 identities are
registered identities; only real worker processes are counted online/active. Registration is not
activity.

## 7. Risks

- Fake activity is the primary danger. The scheduler records real tasks, real process IDs and
  hash-chained events.
- SQLite is a single-host durable queue; it is not distributed.
- Deterministic task executors are not LLM reasoning agents.
- Public pages are static snapshots; no live stream is exposed without a deployed API.
- 24/7 operational claims require measured multi-day uptime, which has not occurred.
