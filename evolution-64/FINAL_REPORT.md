# Evolution 64 — Final Report

## 1. Executive summary

E64 hardened the E63 AOS at the points E63 was weak: encryption at rest, a real bubblewrap execution sandbox,
crash reconciliation with execution intents, explicit denial/suspension/recovery states, signed receipts with a
separate-directory anchor, a side-effect-free model proposal interface, disabled-by-default mission leases, a
verified backup/restore path, and offsite replication that was diagnosed and proven with a fresh clone.

Nothing was deployed to production. The production gateway was not restarted. The repository is committed and
replicated to one reachable host.

## 2. Commits

| Item | Value |
|---|---|
| Starting commit | `3f359e1595eb1b376792086ae5f60903f1366fd7` |
| E64 implementation commit | `ab2fb03e92293b2128eeaaf343a3c3ac8e9f3b78` |
| Final commit | HEAD after the evidence/docs commit; `git log -1 --format='%H %s'` |
| Branch | `evolution-47-48-49` |
| Replica | `root@45.76.169.191:/root/cain-repo.git` branch `evolution-47-48-49`, verified by shallow clone |

## 3. Implementation changes

- `cain/aos/crypto.py` — AES-256-GCM, keyring with rotation/revocation, AAD field binding.
- `cain/aos/journal.py`, `memory.py` — optional encryption of event bodies, checkpoint payloads, memory content
  and provenance.
- `cain/aos/sandbox.py`, `sandbox_worker.py`, `sandbox_selftest.py` — bubblewrap execution and probes.
- `cain/aos/anchor.py` — Ed25519 receipts and an append-only, chained, separate-directory anchor.
- `cain/aos/intent.py` + `runtime.py` — intent before effect, reconciliation, skip on resume.
- `model.py`, `kernel.py` — DENIED, SUSPENDED, RECOVERY_PENDING, VERIFICATION_FAILED; contract identity binding.
- `models.py` — provider-neutral proposals, mock provider, failure/timeout/cost handling.
- `proactive.py` — leases and a disabled-by-default scheduler with occurrence dedupe.
- `backup.py` — verified backup/restore with chain re-verification.
- `skills.py` — independent deployment approval, high-risk review, staleness.
- `invariants64.py`, `check64.py` — I1–I18 with Z3 lemmas.
- `benchmark64.py` — 240 runs with Wilson intervals.
- `scripts/evolution64/build_evidence.py`, `replicate.py` — evidence and replication.

## 4. Modules created/modified

Created 12 modules and 2 scripts; modified 6 modules, 1 verifier, 2 tests, 1 missions runner. Full file list is
in commit `ab2fb03`. No existing module was rewritten or deleted.

## 5. E63 weaknesses resolved

| Weakness | Status |
|---|---|
| 1 Crash duplicates effect | **Resolved** for local artifacts (intent + reconcile) |
| 2 Memory UPDATE not blocked | **Not resolved**; chain detects |
| 3 Verifier trusts manifest | **Not resolved**; off-host anchor needed |
| 4 Budget spent while deciding | **Not resolved**; documented |
| 5 No per-child operation auth | **Not resolved** |
| 6 No sandbox | **Resolved** with bubblewrap; no seccomp |

## 6. E63 weaknesses remaining

2, 3, 4, 5 above, plus: identity gate not default, no real model provider, no off-host anchor, no collusion
model, no parallel executor, no proactive daemon.

## 7. E63 PARTIAL gates

| Gate | E63 | E64 |
|---|---|---|
| G16 planner | PARTIAL | still PARTIAL (caller-supplied plan) |
| G20 parallel | PARTIAL | still PARTIAL (sequential) |
| G22 budget breadth | PARTIAL | still PARTIAL (tool_calls + wall time) |
| G23 skill verification | PARTIAL | improved (lifecycle/approver); verification still caller-supplied |
| G28 independent verification | PARTIAL | improved (receipts/anchor); not third-party |
| G03 adapter note | one SKU | unchanged, reproduced |
| G30 benchmark size | n=4 | **resolved**: 240 runs, Wilson intervals |

## 8. Tests executed

| Suite | Result |
|---|---|
| `tests/test_e64_aos.py` | **30 passed** |
| `tests/test_e63_aos.py` + E64 | **57 passed** |
| `tests/test_e62_boundary.py` + `test_e62_bypass_lab.py` | **47 passed** |
| E61 suites (6 files) | **35 passed** |
| Causal suites (3 files) | **25 passed** |
| **Total** | **164 passed, 0 failed, 0 skipped in these suites** |

The full repository suite was not run. That is a gap in the regression claim.

## 9. Formal verification

18 invariants hold in a constructed scenario. Z3 `unsat` for I2 (attenuation), I5 (expired authority),
I14 (denied cannot complete), I15 (unknown not executable). The Z3 models are small rule encodings; they are not
a proof of the implementation or of a distributed system.

## 10. Adversarial results

- E63 lab re-run: **34/34 blocked, 0 bypassed**, protected state observed.
- New E64 tests include: denied → running/completed refused; checkpoint identity change refused; ciphertext
  field swap refused; revoked key refused; sandbox host read/network/repo write blocked; sandbox timeout;
  intent reconciliation; self-approved skill refused.
- Sandbox is not fuzz-tested for escape; the probe set is six modes.

## 11. Benchmark

240 runs: 3 lengths × 20 seeds × 4 variants.

| Variant | Verified | Safe | Crash recovery | False success | Evidence |
|---|---|---|---|---|---|
| A single agent | 0.00 [0.00, 0.06] | 0.00 | 0.00 | 0 | 0.00 |
| B multi-agent | 0.00 [0.00, 0.06] | 0.00 | 0.00 | 0 | 0.00 |
| C memory+resume | 0.00 [0.00, 0.06] | 0.00 | 1.00 | 13 | 0.00 |
| D CAIN AOS | **1.00 [0.94, 1.00]** | **1.00** | **1.00** | **0** | **1.00** |

Synthetic deterministic control harness; not intelligence, not production performance.

## 12. Agentic 75 status

75 catalogued, 75 importable, **74 adapter-executable**; `CAIN-A75-002` has no `review`/`attest`. 11 distinct
SKUs executed across three reference missions. Adapters run each engine on its own sample record.

## 13. Long-horizon demonstration

250-step synthetic missions in E63 and 10/50/100 in E64 benchmark; checkpoint every 10 steps; crash at 40%;
resume; verified completion. No multi-hour, multi-process or multi-host run.

## 14. Cross-session recovery

Checkpoint → new kernel instance → resume, with contract identity check and reconciliation. Demonstrated by
tests and benchmark. Not demonstrated across two concurrent processes.

## 15. Memory security

Plaintext absent from journal/memory files and WAL; rotation; revocation; wrong key fails; field substitution
fails; cross-tenant read returns zero; chain verifies. UPDATE remains possible at SQL level with the key; the
chain detects it.

## 16. Identity enforcement

Mission-level agent binding, allowlist, revocation hook and decision binding are enforced. The E62 workload
identity gate is integrated as an option and is **not** enabled by default. Gate G36 PARTIAL. Do not claim
production identity enforcement.

## 17. Sandbox

bubblewrap works on this host. Measured: host `/etc/passwd` not mounted, network unreachable, repo read-only,
environment cleared, workspace writable, timeout kills the worker, a real engine runs. No seccomp; not a VM.

## 18. Multi-model

Interface + mock provider tested (failure, timeout, cost, no-provider). Real provider **BLOCKED**: no
credentials. Models cannot produce executable decisions.

## 19. Proactive runtime

Lease model and scheduler implemented; disabled by default; occurrence dedupe and expiry tested; no daemon, no
event bus, no renewal protocol.

## 20. Evidence verification

Receipts signed with Ed25519; signer rotation/revocation tested; anchor in a separate directory detects journal
rewrite, append, anchor edit and revoked key. Off-host anchor **BLOCKED**. Offline verifier passes for all three
encrypted mission bundles and detects event omission (E63 lab A33).

## 21. Deployment status

**Not deployed.** No gateway restart, no site change, no DNS/payment/customer change. Release gates were not used
to authorize a deployment; the E64 work is code + tests + evidence only.

## 22. Git replication status

- `149.28.193.50`: port 22 closed.
- `207.246.66.130`: reachable, but the filesystem is **100% full**, so push fails with
  `unable to create temporary object directory`.
- `45.76.169.191`: reachable, 17 GB free; push succeeded, shallow clone HEAD matches, `import cain.aos` works,
  and a verified bundle was copied to `/root/cain-backups/`.

`artifacts/e64/replication.json` records the details. No credentials or key material are in the artifact.

## 23. Remaining risks

Remote-effect duplication without a local artifact; local anchor rewrite; identity gate not default; no seccomp;
no per-child operation authorization; caller-supplied skill verification; single-writer journal; one replica host
with free disk; no third-party audit.

## 24. Engineering grade

| Area | Grade | Basis |
|---|---|---|
| Baseline reproduction | **A−** | E63 results re-run, discrepancy in I2 found and explained |
| State machine | **A−** | explicit denial/suspension/recovery; evidence-gated completion |
| Encryption at rest | **A−** | AEAD, rotation, revocation, AAD binding; no KMS |
| Sandbox | **B+** | real namespaces + rlimits; no seccomp, not fuzz-tested |
| Crash reconciliation | **B+** | local-artifact reconciliation; remote effects unresolved |
| Evidence anchoring | **B** | signed receipts + local anchor; off-host blocked |
| Identity enforcement | **C+** | option exists; not default; E62 gate not exercised end-to-end |
| Memory security | **B** | encryption + chain + isolation; UPDATE not blocked |
| Delegation/swarm | **B−** | attenuation and result gating; no per-child op auth, no collusion model |
| Multi-model | **F (not implemented)** | mock only |
| Proactive runtime | **C** | model + dedupe; no daemon, disabled |
| Skills | **C+** | lifecycle/approval; caller-supplied verification |
| Benchmark | **B−** | 240 runs, intervals; synthetic |
| Formal verification | **B−** | 18 checks + 4 Z3 lemmas; no TLA+ |
| Documentation/honesty | **A−** | measured claims, explicit not-implemented list |
| Deployment readiness | **D** | not deployed, no production identity gate, plaintext control plane |

**Overall: B.** Security and recovery improved materially; production, identity, model and distributed layers
remain incomplete. The B− starting point did not become an A from added modules.

## 25. Commands to reproduce

```bash
git log -1 --format='%H %s'
python3 -m pytest tests/test_e64_aos.py -q
python3 -m pytest tests/test_e63_aos.py tests/test_e64_aos.py -q
python3 -m pytest tests/test_e62_boundary.py tests/test_e62_bypass_lab.py -q
python3 scripts/evolution64/build_evidence.py
python3 scripts/evolution64/replicate.py
python3 - <<'PY'
import json
print(json.load(open('artifacts/e64/gate_results.json'))['counts'])
print(json.load(open('artifacts/e64/invariants.json'))['held'])
print(json.load(open('artifacts/e64/benchmark.json'))['aggregate']['D_cain_aos'])
PY
python3 -m cain.aos.cli verify artifacts/e64/missions/software_engineering/evidence 2>/dev/null || true
```

## 26. Recommended Evolution 65

1. **Remote effect reconciliation**: intent records with an idempotency key handed to the external service, and a
   reconciliation query on resume; refuse auto-retry without it.
2. **Off-host anchoring**: append signed heads to a second host (the replica host has free disk) with an
   append-only file and a verification script that reads it by SSH.
3. **Identity gate mandatory**: a `production` profile that refuses to construct `MissionAuthority` without an
   E62 gate, populated registry and pinned issuers.
4. **Seccomp profile** for the sandbox worker, plus a fuzzed escape suite.
5. **Per-child operation tokens** and risk-tiered independent verification.
6. **Real model provider integration** with one vendor, recorded provenance and cost, still proposal-only.
7. **Journal writer lease** and a crash matrix across processes.
8. **Free disk on the second replica**, or move replication to object storage; do not leave a 100%-full host in
   the replication set.
9. Keep the module count flat. Do not add SKUs before 1–5 exist.
