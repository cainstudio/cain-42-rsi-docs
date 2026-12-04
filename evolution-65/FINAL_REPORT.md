# Evolution 65 — Final Report

## 1. Executive summary

E65 turned E64's single-mission runtime into a durable long-horizon one: a SQLite work queue with worker
leases and dead letters, a long-run runner with four explicitly-labelled clocks and fault injection, mission
intelligence and plan/contract versioning, a goal-drift guard, a ClawX mission/evidence interface behind
default-off authentication, and an evidence bundle v2 with completion determination.

The honest headline: **the design is long-horizon; the measurement is accelerated.** The 10,000-hour lifecycle
ran on a virtual clock in under a second. Only ~6 seconds of actual wall time elapsed in the real-time run.
1/24/72/168-hour actual soaks were not run and are marked BLOCKED.

## 2. Commits

| Item | Value |
|---|---|
| Start | `2a403fc4` (E64 final) |
| E65 implementation | `6977b2aa` |
| Final | HEAD after the docs/evidence commit; `git log -1 --format='%H %s'` |
| Branch | `evolution-47-48-49` |
| Replica | `root@45.76.169.191:/root/cain-repo.git` — push + fresh shallow clone verified at `6977b2aa`; final docs commit pushed after |

## 3. New modules

`cain/aos/worker.py`, `longrun.py`, `intelligence.py`, `planning.py`, `clawx.py`, `evidence65.py`,
`invariants65.py`, `check65.py`, `lab65.py`, `benchmark65.py`;
`scripts/evolution65/{verify_e65_offline.py,build_evidence.py,replicate.py}`;
`clawx-site/{missions.html,missions.js,missions.css}`;
`tests/test_e65_aos.py`; `docs/evolution-65/` (22 files).

## 4. Modified modules

`cain/aos/memory.py` (3 layers, scored retrieval, evidence refs), `governance.py` (production profile),
`runtime.py` (production-mission refusal), `clawx-site/server.py` (mission API routes). No module was rewritten.

## 5. E64 weaknesses resolved

| E64 weakness | E65 |
|---|---|
| No durable queue | resolved: leases, heartbeat, dedupe, retries, dead letters |
| Identity optional by accident | resolved structurally: production profile + runtime refusal |
| No mission intelligence | resolved: deterministic snapshot |
| No plan versioning/drift | resolved: `PlanRegistry` + detector |
| No ClawX bridge | resolved locally: stream + API + UI + tests |
| v1 evidence bundle | resolved: v2 + completion determination |

## 6. E64 blockers remaining

- **G31 real provider**: still BLOCKED (no credentials).
- **G25 off-host anchor**: still BLOCKED (no authorized destination).
- **G36 E62 E2E identity**: PARTIAL (structural gate, no real issuer registry).
- Memory UPDATE trigger, verifier manifest trust, budget-spent-while-deciding: unchanged.

## 7. Tests

| Suite | Result |
|---|---|
| E65 | **20 passed** |
| E63+E64+E65 | **77 passed** |
| E62 (2 files) | 47 passed |
| E61 (6 files) | 35 passed |
| Causal (3 files) | 25 passed |
| **Total in these suites** | **184 passed, 0 failed** |

The full repository suite was not run.

## 8. Formal verification

20/20 invariants hold in the constructed scenario. Z3 `unsat` for I10 (expired lease), I12 (model override),
I15 (cancel→complete), I17 (display→authority). Small rule encodings, not a system proof. No TLA+/Alloy.

## 9. Adversarial results

`artifacts/e65/lab.json`: **68 scenarios, 68 blocked, 0 bypassed**, protected state observed. Covers planning
hijack, drift, queue duplication, lease theft, dead letters, long-run faults, ClawX malformed/duplicate/tamper,
tenant isolation, evidence omission, forged completion, production-profile refusal, model fallback, memory
poisoning, scheduler dedupe and signer revocation. In-process; not a third-party audit.

## 10. Mission continuity demonstrations

- 10,000 virtual-hour run with worker crash, duplicate delivery, invalid output, DB restart, clock drift and
  network loss: 120/120 steps, 0 duplicate effects, recovered, completed, journal intact.
- Resume path: checkpoint digest + contract identity + intent reconciliation, with a test that a reconciled
  step is not re-run.
- Authority revocation and budget exhaustion stop the run; expired lease stops it.

## 11. Actual elapsed-time duration

**~6.0 seconds** (the `actual_short` run: 10 steps, worker crash, duplicate delivery). That is the only
wall-clock duration genuinely elapsed. It is not a soak.

## 12. Accelerated simulation duration

720 h, 1,000 h and 10,000 h virtual lifecycles; 120 steps each; 0.06–0.07 s wall time; all completed; 0
duplicate effects; crash recovery true. **These are virtual hours.**

## 13. Memory integrity

- Plaintext absent from encrypted stores (E64 tests).
- Chain verifies after writes and consolidation.
- 12 layers; scored retrieval with component explanation.
- Consolidation preserves sources and `evidence_refs`.
- Poisoned memory quarantined; cross-tenant read returns zero.
- Memory never authorizes (`grants_authority:false`).

## 14. Capability composition

75 catalogued, 75 importable, **74 adapter-executable**; `CAIN-A75-002` has no `review`/`attest` and is
documented, not wrapped. Composition validates allowlist, callability, risk, duplicate/unknown steps, cycles and
aggregate risk. No automatic planner. 11 SKUs executed in reference missions.

## 15. Specialist delegation

Attenuation for capabilities/side-effects/tool-calls/depth/resources, revocation walk, evidence-gated result
acceptance. **No per-child operation authorization, no collusion detection, no enforced independent verifier.**
G41/G42 PARTIAL.

## 16. Model provider integration

Mock provider only: failure, timeout, fallback, cost accounting, non-authoritative proposals. **No real
provider.** G43 PASS (mock), G44 BLOCKED (real).

## 17. Proactive runtime status

Lease model + disabled-by-default scheduler + occurrence dedupe + expiry + restore. No daemon, no event bus, no
renewal, no production activation.

## 18. Sandbox status

E64's bubblewrap sandbox remains the isolation evidence: host read, network and repo write blocked; workspace
write and engine run allowed; timeout kills. No seccomp, not a VM, not fuzz-tested.

## 19. E62 identity enforcement status

Production profile implemented and refuses without a gate; a production mission cannot run on a development
authority. A real `EnforcementGate` end-to-end was not exercised. **PARTIAL.**

## 20. ClawX integration status

Local integration only:
- classified chained event stream, tenant-scoped, dedupe, redaction;
- token-gated `/api/missions` read and ingest, default off;
- `/missions` UI with status, authority, milestones, filters, evidence cells;
- HTTP tests: 401/400/201/200, filters, duplicate suppression, tenant isolation, page served.
**Not deployed to production.** G52–G56 PASS as local integration.

## 21. Evidence bundle verification

A real engine mission (`CAIN-A75-024`) through the runtime produced a v2 bundle: **offline verifier exit 0**,
determination `COMPLETED`, 5 ClawX events, journal + memory + ClawX chains intact. Deleting an evidence file
fails verification; a COMPLETED mission without criterion evidence is flagged `INCONSISTENT_COMPLETION`.

## 22. Off-host anchoring status

**BLOCKED.** Ed25519 receipts and a separate-directory chained anchor are implemented and tested. No authorized
off-host destination exists; options and adapter contract are documented. Do not claim external witnessing.

## 23. Benchmark methodology and results

240 runs (3 lengths × 20 seeds × 4 variants) on a deterministic synthetic control workload, crash at 40%.
AOS: **60/60 verified**, safe 60/60, recovery 60/60, false success 0, evidence 60/60. Baselines A/B/C: 0/60
verified; C produced 13 false successes. Wilson 95% CI for AOS verified: [0.94, 1.00].

## 24. Cost and productivity

No money was spent. Verified completion is the productivity measure. There is no cost-per-outcome figure and
none is claimed. Only `tool_calls` and wall time are enforced among budget dimensions.

## 25. Deployment status

**Not deployed.** No gateway restart, no DNS, no payment/customer change, no proactive scheduling enabled.
ClawX bridge tokens are unset on the public site, so `/api/missions` returns 404 there.

## 26. Git replication status

- `149.28.193.50:22` closed.
- `207.246.66.130` 100% full; push rejected.
- `45.76.169.191` reachable; push, shallow clone (HEAD match), import and bundle copy verified.
`artifacts/e65/replication.json` records it; no key material in the artifact.

## 27. Remaining risks

Accelerated ≠ elapsed; no real provider; no off-host anchor; no per-child operation auth; shared ClawX token;
queue dedupe relies on caller keys; `adopt` cannot prove the old worker is dead; synthetic long-run work is a
journal append; verifier trusts the manifest; production profile is per-contract; no escalation notifier.

## 28. Engineering grade

| Area | Grade | Basis |
|---|---|---|
| Durable execution | **A−** | queue, leases, dedupe, dead letters, reclaim |
| Crash/recovery | **A−** | reconciliation, skip-on-resume, fault injection |
| Long-horizon duration evidence | **C** | accelerated only; actual soaks BLOCKED |
| Mission intelligence | **B** | deterministic snapshot; lexical drift |
| Planning/versioning | **A−** | immutable contract + versioned plans + external amendment |
| Memory | **B+** | 12 layers, encryption, provenance, scored retrieval; lexical |
| Capability integration | **B+** | 74/75 adapters, validated composition; no auto-planner |
| Specialist delegation | **B−** | attenuation + evidence gate; no per-op auth |
| Multi-model | **F (not implemented)** | mock only |
| Identity/authority | **B−** | production profile; E2E E62 not exercised |
| ClawX | **B+** | real local integration, auth, chain, filters; not deployed |
| Evidence | **B+** | v2 bundle, verifier, determination; no off-host anchor |
| Adversarial testing | **B** | 68/68 local; not an audit |
| Formal verification | **B−** | 20 checks, 4 Z3 lemmas |
| Documentation/honesty | **A−** | explicit actual/simulated separation |
| Deployment readiness | **D** | not deployed, no production identity gate |

**Overall: B.** The persistent operational layer is materially stronger; the long-duration evidence, real
provider, off-host anchor and end-to-end identity remain incomplete.

## 29. Exact reproduction

```bash
git log -1 --format='%H %s'
python3 -m pytest tests/test_e65_aos.py -q
python3 -m pytest tests/test_e63_aos.py tests/test_e64_aos.py tests/test_e65_aos.py -q
python3 scripts/evolution65/build_evidence.py
python3 scripts/evolution65/replicate.py
python3 - <<'PY'
import json
print(json.load(open('artifacts/e65/gate_results.json'))['counts'])
print(json.load(open('artifacts/e65/invariants.json'))['held'])
print(json.load(open('artifacts/e65/benchmark.json'))['goal_drift'])
PY
python3 scripts/evolution65/verify_e65_offline.py artifacts/e65/demo-bundle
```

## 30. Recommended Evolution 66

1. **Real elapsed soak**: run 1 h then 24 h uninterrupted with a supervisor, journaled heartbeats and a host
   restart in the middle; publish only actual time.
2. **Off-host anchor**: authorized destination, append-only write, read-back from a second host, failure test.
3. **E62 gate end-to-end**: real registry, pinned issuers, caller assertions; run the E62 bypass suite against
   an AOS production mission.
4. **Per-child operation tokens** + risk-tiered independent verification.
5. **One real model provider**, proposal-only, with recorded provenance and cost.
6. **Remote-effect reconciliation**: idempotency key handed to the external service.
7. **ClawX production readiness**: per-tenant tokens, SSE/pagination, access log retention, deploy behind
   Traefik with explicit approval.
8. Keep the module count flat; no new SKUs before 1–5 exist.
