# Evolution 78 — Last-Mile Evidence Integration

**Source:** `cain/cain2027/e78_lastmile/`, artifacts at `artifacts/e78/`  
**Collective evidence:** `artifacts/e78/collective/`  
**Production deployment:** none.

## Cross-host execution and partition drill

From `artifacts/e78/crosshost_mission.json`:

- Remote host `45.76.169.191` / `vultr`
- Remote task **PASS**, remote signature verified, payload binding valid
- Independent recompute digest agreement **true**
- Replay attempt **refused**
- Blackhole partition **blocked**, not accepted, **recovered**, route removed
- Trust scope **TOFU / same administrative domain**
- Independent witness **none**

## Cloud model attempt

From `artifacts/e78/cloud_mission.json` (corrected interpretation):

- Provider discovery HTTP **200**
- Provider **Anthropic**
- Real HTTP attempts **6**
- Tasks verified **0**
- Failure: HTTP 400, **credit balance too low**
- Input/output tokens **0 / 0**
- Final class **BLOCKED_BILLING**
- **Not a successful live model call**

## Trust and off-host anchor

- Pinned key fingerprint `36646c89b6ecfa957bd1397f6e8a42dbe04b777cdfb8103581b6bca5695533c5`
- Custody: **pinned local file**
- Out-of-band publication: **not performed**
- Append-only remote anchor: `/root/.cain-e78/anchors/e78-anchor.log`
- Append-only attribute verified; read-back matched
- Same administrative domain; **0 witness cosignatures**
- Rekor public timestamp: **not attempted** (public publication requires operator approval)

## One-hour campaign

- Status **COMPLETED**
- UTC start `2026-11-15T00:22:36.958182+00:00`
- UTC end `2026-11-15T01:22:37.001153+00:00`
- Actual elapsed **3,600.043 s**
- Cycles **3,578**
- Executed / independently verified **3,578 / 3,578**
- Failures **0**
- Checkpoint chain **59 checkpoints, valid**
- Clock **actual wall clock**, no virtual time

This establishes one hour on one host. It does not establish 6/24/72/168-hour endurance.

## Last-mile verifier

Result: **40/41 checks**, grade **C+ / 6.92**. The only failure is
`rekor_record_present`; no Rekor entry exists. The collective verifier passes **17/17**.

## Combined status

- Cross-host + partition: **PASS (one development replica)**
- Cloud inference: **BLOCKED_BILLING**
- Trust anchor: **pinned local + append-only same-domain; no external witness**
- 1-hour endurance: **PASS**
- 6h+ endurance: **BLOCKED**
- Production readiness: **NO**
