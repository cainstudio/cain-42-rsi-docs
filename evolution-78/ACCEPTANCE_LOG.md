# Evolution 78 — Acceptance Log

**Branch:** `evolution-78`  
**E77 acceptance baseline:** `492daa1dceaa57cacef6bf7e5f7eb3718ca66bc3`  
**Implementation commit:** `05f175930` (collective layer)  
**Production deployed:** no

## Commands

```bash
python3 scripts/evolution77/verify_e77_offline.py artifacts/e77
python3 -m pytest tests/test_cain2027_e77.py -q

python3 scripts/evolution78/fetch_memorycraft.py --out-dir /tmp --with-sample
python3 scripts/evolution78/build_e78_all.py --skip-e77-tests
python3 -m pytest tests/test_cain2027_e78.py -q
python3 scripts/evolution78/verify_e78_offline.py artifacts/e78/collective

python3 -m pytest tests/test_cain2027_e78_lastmile.py -q
python3 scripts/evolution78_lastmile/verify_e78_offline.py artifacts/e78/bundle \
  --pinned-fingerprint 36646c89b6ecfa957bd1397f6e8a42dbe04b777cdfb8103581b6bca5695533c5
```

## Results

| Check | Result |
|---|---|
| E77 offline verifier | **27/27** |
| E77 acceptance tests | **13 passed** |
| E78 collective tests | **13 passed** |
| E78 last-mile tests | **10 passed** |
| E78 combined tests | **36 passed / 0 failed / 0 skipped** (13 E77 + 13 collective + 10 last-mile) |
| Collective offline verifier | **17/17**, verified=true |
| Last-mile offline verifier | **40/41**, one failure: `rekor_record_present` |
| 1-hour campaign | **3,600.043 s**, 3,578/3,578 verified, 0 failures |
| Cross-host task | PASS; replay refused; partition blocked/recovered |
| Cloud | BLOCKED_BILLING; 6 attempts, 0 verified |
| Production | **BLOCKED** |

## Evidence

- Collective bundle SHA-256: `6c7aa70d7c6753765a446b3199c83e5e9aa3fd0c1ae03338da4440e1189bb6f2`
- Collective Merkle root: `a148a43743223694cfc5ec9cf1f75c1799ce99ec0b870aed66c8fdcd86afa260`
- Last-mile manifest SHA-256: `3eb0ad8f0f7824d54dad888906ef18429aa98144e9439c2d59699cc40c37d50d`
- Last-mile Merkle root: `2e290f032a6502f849fc8d73194cc2f65ba1ed7ee6b7ca780036995c04b7b9cb`
- Pinned anchor fingerprint: `36646c89b6ecfa957bd1397f6e8a42dbe04b777cdfb8103581b6bca5695533c5`
- Remote append-only anchor: `/root/.cain-e78/anchors/e78-anchor.log` (same admin domain, 0 witnesses)
- Rekor: **not published**

## Honesty notes

The tests are same-project tests. The key is locally pinned; out-of-band publication was not
performed. The remote anchor is append-only but same-domain. Cloud inference did not succeed.
No 6/24/72/168-hour campaign, 1,000-agent run, hardware isolation or third-party audit exists.
