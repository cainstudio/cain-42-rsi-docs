# E78-L — Acceptance Log

**Entity:** FIRME AI CORPORATION  
**Branch:** `evolution-78`  
**Baseline:** E77 final `492daa1dc`

## Commands

```bash
python3 scripts/evolution78_lastmile/build_e78.py --wait-endurance
python3 -m pytest -q tests/test_cain2027_e78_lastmile.py
cd artifacts/e78-lastmile/bundle
python3 source/scripts/evolution78_lastmile/verify_e78_offline.py . \
  --pinned-fingerprint 4b1dc66d0d5620a31f3215829f44db282da583b3ea1c22eddb659b62f60ed861
```

## Results

| Check | Result |
|---|---|
| E78-L tests | **10 passed, 0 failed** |
| Standalone verifier | **48/48 checks** after the real 1-hour campaign |
| Cross-host task | **PASS** (signature, binding, independent digest) |
| Replay refusal | **PASS** (`REPLAY_REFUSED`) |
| Partition drill | **PASS** (blocked, no accepted result, route removed, recovered) |
| 1-hour campaign | **COMPLETED**, 3,600.043 s, 3,578 verified, 0 failures, 59-checkpoint chain valid |
| Cloud model | **BLOCKED_BILLING** (HTTP 400, zero tokens) |
| Rekor anchor | **ANCHORED**, online read-back confirmed |
| Off-host append-only anchor | **PASS** (`chattr +a`, read-back matched) |
| Grade | **C+ (6.92 / 10)** |
| Production-ready | **NO** |

## Signed evidence

- Trust anchor fingerprint: `4b1dc66d0d5620a31f3215829f44db282da583b3ea1c22eddb659b62f60ed861`
- Rekor UUID `108e9186e8c5677aa701923c8daf242f4f9c822fee81e6744c5dca85afed75e0a0d6712d6d8354b3`,
  log index `3890934429`, integrated time `1794705872`, online read-back `true`.
- Bundle manifest SHA-256: see `artifacts/e78-lastmile/e78_master_summary.json`.

## Honesty notes

- The 1-hour campaign is one hour, not six, one day, or one week.
- The cross-host replica is in the same administrative domain; it is not an independent
  witness.
- The Rekor entry is a public timestamp, not an audit.
- The grade is computed from the 13 measured dimensions; it is not edited to reach A.
