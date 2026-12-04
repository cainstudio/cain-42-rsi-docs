# Evolution 64 — Long-Horizon Runtime Hardening

Starting point: E63 AOS (`cain/aos/`, 30 docs). E64 hardens the six E63 weaknesses and adds the operational
primitives E63 lacked.

**Status: reference implementation. Not deployed. Not independently audited.**

## Read this first

| Document | Why |
|---|---|
| `BASELINE_AUDIT.md` | what actually existed, reproduced E63 numbers, replication diagnosis |
| `ARCHITECTURE.md` | module map and new execution path |
| `ACCEPTANCE_GATES.md` | 48 gates with status, derived from executed checks |
| `LIMITATIONS_AND_UNVERIFIED_CLAIMS.md` | what is not built and must not be claimed |
| `FINAL_REPORT.md` | measured results, grades, E65 plan |

## What changed in one screen

| Problem (E63) | E64 response |
|---|---|
| Plaintext stores | AES-256-GCM fields + separate 0600 keyring, rotation/revocation |
| No sandbox | bubblewrap: no network, read-only repo, private workspace, rlimits, timeout |
| Crash could duplicate an effect | execution intent + artifact reconciliation; reconciled steps never re-run |
| No explicit denial state | `DENIED`, `SUSPENDED`, `RECOVERY_PENDING`, `VERIFICATION_FAILED` with typed edges |
| Local-only tamper evidence | Ed25519 receipts + separate-directory anchor chain |
| No model interface | provider-neutral proposals; mock tested; real provider BLOCKED |
| No proactive model | mission leases + disabled-by-default scheduler with dedupe |
| No restore test | verified backup/restore with chain re-verification |
| Offsite replication unclear | diagnosed; verified push + fresh clone to one reachable host |

## Measured (2026-11-13)

- 30 E64 tests; 164 tests across E64/E63/E62/E61/causal; 0 failures in those suites.
- 18/18 E64 invariants; Z3 `unsat` for I2, I5, I14, I15.
- 34/34 E63 lab attacks blocked, 0 bypassed.
- 240-run benchmark: AOS 60/60 verified, baselines 0/60; AOS false success 0, C false success 13.
- 74/75 Agentic 75 engines adapter-executable.
- Sandbox probes: host read, network, repo write blocked; workspace write and engine run succeed.
- 45 PASS / 1 PARTIAL / 2 BLOCKED / 0 FAIL acceptance gates.

## Commands

```bash
python3 -m pytest tests/test_e64_aos.py -q
python3 scripts/evolution64/build_evidence.py
python3 -m cain.aos.cli invariants
python3 -m cain.aos.cli missions --out /tmp/e64
python3 scripts/evolution64/replicate.py
```
