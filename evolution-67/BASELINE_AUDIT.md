# Baseline Audit — Evolution 67

| Item | Value |
|---|---|
| Branch | `evolution-47-48-49` |
| E66 final | `9e8aa8399c36419a5c1aab885d3e6cf46b51b843` (verified present, was HEAD) |
| E66 implementation | `ac6da61c` (present) |
| E66 gates | 83 PASS / 3 PARTIAL / 6 BLOCKED / 0 FAIL (verified) |
| Host | 8 CPUs, 30 GB RAM (~15 GB available), 285 GB free |
| Providers | none configured (`OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `CAIN_OLLAMA_URL` absent) |
| bubblewrap | present and functional |

## E66 gaps mapped to E67

| E66 gap | E67 |
|---|---|
| Workers were in-process objects | **real OS-process workers** with JSON-line protocol, grants, heartbeats, restart |
| No fleet scaling | real 1/5/10/25/50/**100** processes tested; 250+ BLOCKED (memory) |
| Provider adapters unexercised | adapters/records extended; **real provider still BLOCKED** (no credentials) |
| No reference missions | three deterministic missions executed by real workers with verified artifacts |
| Evidence v3 | **v4** adds fleet, provider records, endurance, anchoring, references |
| ClawX basic | fleet overview, workers, providers; operator controls not implemented |
| Off-host anchor BLOCKED | **still BLOCKED** |
| Actual long soaks BLOCKED | **still BLOCKED** (actual short ~8 s only) |

## Technical risks

- 100 workers consume ~10.6 GB RSS; 250+ would exceed host memory. The fleet bound is mandatory.
- Worker protocol is stdin/stdout over pipes; a worker that hangs blocks its own task, not the parent.
- `bwrap` mode provides mount/network isolation; process mode does not.
- No real provider, issuer registry or off-host destination.

## Reproduce

```bash
git log -1 --format='%H %s'
python3 -c "import json;print(json.load(open('artifacts/e66/gate_results.json'))['counts'])"
python3 -m pytest tests/test_e67_aos.py -q
```
