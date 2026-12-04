# Baseline Audit — Evolution 65

## Git

| Item | Value |
|---|---|
| Branch | `evolution-47-48-49` |
| Known E64 start | `3f359e15` (verified present in history) |
| Known E64 implementation | `ab2fb03e` (verified present) |
| Known E64 final | `2a403fc4` (verified present; was HEAD at E65 start) |
| Dirty at E65 start | 73 generated site/evidence artifacts (not discarded) |
| Repo size | ~707 MB, single-host SQLite stores, Python 3.14.4 |

E64's reported gate counts were reproduced from `artifacts/e64/gate_results.json`:
**45 PASS / 1 PARTIAL / 2 BLOCKED / 0 FAIL**. E64 tests re-ran: 30 E64, 47 E62, 35 E61, 25 causal, 57 E63+E64.

## E64 blockers, investigated

### G36 — E62 identity enforcement optional

Confirmed in `cain/aos/governance.py` at E64: `MissionAuthority(e62_gate=None)` was a valid development
authority, and nothing refused a production mission without it.

E65 change: a `production` profile exists and is structural, not advisory.

- `MissionAuthority(require_identity=True)` raises `PermissionError` if no gate is configured.
- `MissionAuthority.production(e62_gate=...)` requires a gate object with `pre_authorize`.
- `GovernedRuntime` refuses a mission whose contract has `execution_policy.profile == "production"` when the
  authority is not `production_ready`, with `IDENTITY_GATE_REQUIRED`.

Status remains **PARTIAL** for the full gate because a real E62 `EnforcementGate` (pinned issuer commit,
populated identity registry, revocation store) was not constructed end-to-end in this evolution. The default is
now secure-and-refuse rather than silently ungoverned.

### G25 — off-host evidence anchoring blocked

Confirmed: `RemoteAnchor` is an interface with `enabled=False`, and no off-host destination has been authorized
for evidence. The two reachable replica hosts (below) receive source code, not mission evidence. Sending
customer/tenant evidence off-host without authorization would violate the instruction; G25 stays **BLOCKED**.
E65 adds the local adapter, chain verification, failure behaviour and the options analysis in
`OFF_HOST_ANCHORING.md`.

### G31 — real model provider blocked

Confirmed: `cain/aos/models.py` contains the provider interface, `MockProvider`, cost accounting, timeout and
fallback tests. No provider credentials are configured. G31 stays **BLOCKED**; no vendor integration is claimed.

## Offsite replication state

| Host | Port 22 | Disk | Replication |
|---|---|---|---|
| `149.28.193.50` | closed | unknown | unreachable |
| `207.246.66.130` | open | **100% full** | push rejected (no temp object dir) |
| `45.76.169.191` | open | 78% (17 GB free) | usable with `~/.ssh/cain42_cluster` |

The E64 final commit is present at `45.76.169.191:/root/cain-repo.git`; E65 re-verifies after commit.

## E64 weaknesses carried into E65

1. Memory UPDATE not trigger-blocked (chain detects).
2. Offline verifier trusts its manifest (off-host anchor needed).
3. Budget consumed while deciding.
4. No per-child operation authorization in the swarm.
5. No real model provider.
6. Identity gate not exercised end-to-end.

E65 addresses 3–6 partially and 1–2 not at all; see `LIMITATIONS_AND_UNVERIFIED_CLAIMS.md`.

## Reproduction

```bash
git log --oneline -6
python3 -m pytest tests/test_e64_aos.py tests/test_e63_aos.py -q
python3 -c "import json;print(json.load(open('artifacts/e64/gate_results.json'))['counts'])"
python3 -c "from cain.aos.governance import MissionAuthority; MissionAuthority(require_identity=True)"
```
