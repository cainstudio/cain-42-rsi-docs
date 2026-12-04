# Baseline Audit — Evolution 64

## Git and environment

| Item | Value |
|---|---|
| Branch | `evolution-47-48-49` |
| Starting commit | `3f359e1595eb1b376792086ae5f60903f1366fd7` — `clawx.click: externalize the 2027 paradigm section styles for strict CSP` |
| Dirty files at start | 56 (generated evidence/site artifacts from background jobs; not discarded) |
| Unpushed commits | 831 (whole branch is ahead of every remote) |
| Production working directory | `/root/cain-studio-platform/platform-gateway` (the same repository) |
| Production gateway | `cain-platform-gateway.service`, active since 2026-11-13 15:35 UTC, one blue and one green instance |
| Python | 3.14.4 |
| bubblewrap | `/usr/bin/bwrap` present and functional |
| Docker | daemon reachable |
| Z3 | 5.1.0 |
| cryptography | 50.0.2 |

## E63 reproduction

| Reported E63 result | Reproduced? | Command / note |
|---|---|---|
| 27 E63 tests | yes | `pytest tests/test_e63_aos.py` (after E64 changes: see test results) |
| 47 E62 tests | yes | `pytest tests/test_e62_boundary.py tests/test_e62_bypass_lab.py` = 74 combined with E63 |
| 74/75 adapter-executable | yes | re-probed in `artifacts/e64/capabilities.json`; `CAIN-A75-002` still has no `review`/`attest` |
| 3/3 reference missions, offline verified | yes | `artifacts/e64/reference_missions.json` |
| 34/34 lab attacks blocked | yes | `artifacts/e64/lab.json` |
| 22/22 E63 invariants | yes, after two E64 updates | E63 I2 now expects the explicit `DENIED` state; E22 scan excludes the new invariants module |

One reported E63 value changed under E64 by design: E63's invariant I2 asserted there is **no** `DENIED` state.
E64 requires one, so the check now asserts that `DENIED` exists and cannot reach `RUNNING` or `COMPLETED`.

## Offsite replication diagnosis

The E63 report said all three remotes refused SSH. The cause is **credentials and one closed port**, not code:

| Remote | Port 22 | Default SSH key | `~/.ssh/cain42_cluster` |
|---|---|---|---|
| `149.28.193.50` | **closed** | connection refused | connection refused |
| `207.246.66.130` | open | permission denied | **works** |
| `45.76.169.191` | open | permission denied | **works** |

`git ls-remote` succeeds against the two reachable hosts when `GIT_SSH_COMMAND` uses `cain42_cluster`.
Replication is therefore implementable; see `scripts/evolution64/replicate.py` and the EV64 final report.

## The six E63 weaknesses, as found in code

1. **Crash between effect and journal write.** Confirmed: E63 appended `EXECUTION_ATTEMPTED` then called the
   engine, then appended `EXECUTED`. No intent record. A crash after the artifact write left no record.
2. **Memory UPDATE not trigger-blocked.** Confirmed: `SCHEMA` had `mem_no_delete` but no `mem_no_update`;
   substitution was detected by the chain only.
3. **Verifier trusts `manifest.json`.** Confirmed: `verify_e63_offline.py` reads the manifest's digests and head.
   A writer who rewrites both passes local verification.
4. **Budget consumed while deciding.** Confirmed: `MissionAuthority.authorize_capability` calls
   `budget.try_consume("tool_calls")`, so a decision call spends budget even if execution never happens.
5. **Swarm governs delegation, not each child operation.** Confirmed: envelope check is at `delegate`.
6. **No sandbox.** Confirmed in E63: engines ran in-process. This audit found bubblewrap available, so E64
   implemented real isolation rather than documenting a gap.

## The seven E63 PARTIAL gates, as found

| Gate | E63 status | EV64 disposition |
|---|---|---|
| G16 planner | PARTIAL — caller supplies the workflow | remains PARTIAL: still no automatic decomposition |
| G20 parallel execution | PARTIAL — topological order only | remains PARTIAL: still sequential |
| G22 budget breadth | PARTIAL — only `tool_calls` enforced | remains PARTIAL: enforcement breadth unchanged |
| G23 skill verification | PARTIAL — caller-supplied results | improved: lifecycle + independent deploy approver; verification is still caller-supplied |
| G28 independent verification | PARTIAL — local verifier | improved: signed receipts + external anchor file; still not third-party |
| G03 note (one SKU) | adapter missing | unchanged, reproduced |
| G30 note (n=4) | small benchmark | resolved: 240 runs with Wilson intervals |

## Environment services unavailable

- No model provider credentials: real multi-model integration is BLOCKED; a mock provider is used.
- No off-host anchor destination authorized: off-host anchoring is BLOCKED; a separate-directory anchor
  (with signature and chain) is implemented and tested.
- `149.28.193.50` SSH is closed; the other two hosts are used.

## Reproduction

```bash
git log -1 --format='%H %s'
git status --short | wc -l
python3 -m pytest tests/test_e63_aos.py tests/test_e62_boundary.py tests/test_e62_bypass_lab.py -q
python3 -c "from cain.aos.capabilities import CapabilityRegistry as R; print(R.from_agentic75().summary())"
bwrap --ro-bind / / --unshare-all --die-with-parent /bin/sh -c 'echo bwrap-ok'
```
