# E78-L — Reproduction

## 1. Build

```bash
cd /root/cain-studio-platform
python3 scripts/evolution78_lastmile/build_e78.py
```

This runs, in order:

1. Creates or loads the Ed25519 evidence anchor at `artifacts/e78-lastmile/trust_anchor.json`.
2. Attempts the governed cloud mission (records the exact HTTP result; no fabricated text).
3. Runs the cross-host mission: grant, single-use ticket, remote signature, replay test,
   blackhole partition, recovery.
4. Copies the running 1-hour campaign into the artifact directory.
5. Runs `tests/test_cain2027_e78_lastmile.py`.
6. Computes the release gate and scorecard from the measured records.
7. Builds the signed bundle, records its evidence root in Sigstore's public Rekor log,
   appends the same root to the remote append-only log, and runs the standalone verifier.

## 2. One-hour campaign (separate, long-running)

```bash
nohup setsid python3 scripts/evolution78_lastmile/endurance_1h.py \
  --seconds 3600 --cycle-seconds 1.0 \
  > artifacts/e78-lastmile/logs/endurance_1h.out 2>&1 &
```

The campaign writes `artifacts/e78/endurance_1h_campaign.json` (legacy path used by the
already-running process) and checkpoints every 60 s. The build script copies both files.
To write directly to E78-L, pass `--out artifacts/e78-lastmile`.

## 3. Verify offline

```bash
cd artifacts/e78-lastmile/bundle
python3 source/scripts/evolution78_lastmile/verify_e78_offline.py . \
  --pinned-fingerprint 4b1dc66d0d5620a31f3215829f44db282da583b3ea1c22eddb659b62f60ed861
```

Exit codes: `0` verified, `2` missing pin, `3` integrity failure, `4` claim failure.

A 5-second run labelled as one hour fails `endurance_really_one_hour`. A bundle that claims
`REAL_CLOUD_MODEL` with zero verified tasks fails `cloud_claim_supported`. A grade of A
without A evidence fails `no_false_a_grade`.

## 4. Tests

```bash
python3 -m pytest -q tests/test_cain2027_e78_lastmile.py
```

Covers anchor pinning, sandbox refusal, parameter binding, short-run rejection, 1-hour
recognition, composite arithmetic, and the mandatory pinned fingerprint.
