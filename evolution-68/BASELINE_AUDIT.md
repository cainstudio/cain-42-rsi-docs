# Baseline Audit — Evolution 68

| Item | Value |
|---|---|
| Branch | `evolution-47-48-49` |
| E67 final | `68ab90416e8327ece36e0a1f12501a0871c6da36` (verified, was HEAD) |
| E67 implementation | `7a137538` (present) |
| E67 gates | 103 PASS / 4 PARTIAL / 9 BLOCKED / 0 FAIL |
| Host | 8 vCPU, 30 GB RAM (13–15 GB available), 285 GB disk |
| Remote replica | `45.76.169.191` reachable (14 GB free) |
| Providers | none configured (0 real calls in E67) |

## E67 gaps mapped

| Gap | E68 response |
|---|---|
| 100 workers max | pre-fork COW workers: **250 / 500 / 1,000 real processes** |
| No multi-host | SSH worker transport exercised against the replica host |
| No scheduler/backpressure | `scheduler.py` with host registry, placement, in-flight and rate bounds |
| ClawX no durable storage | `evidence_store.py`: SQLite index + content-addressed objects + bundles |
| Public API 404 | `/api/public/missions` implemented behind `CLAWX_PUBLIC_DEMO` (default off) |
| Off-host anchor BLOCKED | `ssh_anchor.py` appends signed heads to the replica host (PARTIAL: same admin domain) |
| Endurance | 1,000 workers × 15–20 s → measured aggregate worker-hours; 10,000 h target not reached |
| Real provider | still **BLOCKED** (no credentials) |
| Host reboot | still **BLOCKED** (no orchestration) |
| Real issuer registry | still **PARTIAL** |

## Technical risks

- RSS sum per worker is misleading; PSS is the honest measure (~5.3 MB/worker at 1,000 forked workers).
- Fork mode shares UID/filesystem with the parent; only bwrap exec workers are isolated.
- Remote worker uses SSH pipes; a network partition looks like a dead pipe.
- Evidence store is local durable storage, not off-host durability.
- `ssh_anchor` is a different host but the same operator; not independent witnessing.

## Reproduction

```bash
git log -1 --format='%H %s'
python3 -c "import json;print(json.load(open('artifacts/e67/gate_results.json'))['counts'])"
python3 -m pytest tests/test_e68_aos.py -q
```
