# Evolution 82 — Witnessed Authority

**Built:** 2026-11-16
**Also covers:** Evolution 83 — live Byzantine equivocation containment (§4.3), built 2026-11-16/17.
**Scope:** cluster truth, the evidence plane, and the first independent-witness client. Not a new moat: this completes **Moat 4 (Execution Provenance & Attestation)**.
**Start state:** live cluster `DEGRADED` (views `[68, 69]`), four cluster generations running, the public status endpoint reporting a different cluster, and the transparency log at `witness_cosignatures: 0` and **not covering the live cluster**.

---

## 1. Result

| Measure | Before (21:08 UTC) | After (21:45 UTC) |
|---|---|---|
| PBFT verdict (`byzantine_health.py`) | **DEGRADED** — `VIEW_SPREAD [68, 69]`, `LAGGING_REPLICAS` | **SAFE** — all four at view 68, app hash `6c12425d5cd1` |
| Primary divergence | `node-2` advertised itself as primary of view 69 | none |
| Quarantined cluster still running | `cain-mr-02` restart counts **52 / 64 / 137** | stopped on all hosts; restart policy `no`; autoheal freeze list |
| LAX memory | ~2.5 GB in page cache under a crash loop | 1.1 / 3.4 GB used, `mr2` gone |
| Public `/api/v1/cluster/status` | `cluster-cain-001`, `healthy_nodes: 4`, `pbft_view: 0`, no scope | same membership data, but `scope: gateway_membership_only` + `pbft_verdict: SAFE` + basis fields |
| PBFT health served publicly | none | `GET /api/v1/cluster/pbft/health`, `GET /api/v1/cluster/truth` |
| Live cluster in the transparency log | **no** | yes — `clawx.click/tlog/cain-mr-03`, RFC 6962, published |
| Witness cosignatures | 0 | **1 operator-operated, 0 independent** — protocol proven end to end across two hosts; independence still needs a public witness |
| Offline log verifier | none | `verify_tlog_offline.py` (stdlib + `cryptography`, no CAIN imports) |
| Live failover evidence | none | paused primary for 40 s → view 82, quorum commit verified, converged in 18.9 s (`live-primary-failover.json`, 8/8 checks) |
| View-change evidence bundle | none | disposable 4-node run: killed primary, view 0→1, 30/30 verifier checks, 152 certificates |
| Byzantine (equivocation) evidence | none | disposable 4-node run with an equivocating primary: 3/3 honest proofs, quarantine, view 1, 30/30 checks |

`SAFE` here is the cluster's own cross-node verdict. It is not an audit and not independent: the keys are still agreed from the cluster itself (`keys_source: "cross-node agreement (not independent of the cluster)"`). The live drill is a crash/hang fault; the disposable bundle is a killed-primary failover. Neither is a live Byzantine fault.

---

## 2. Seven defects found and fixed

### D1 — A quarantined cluster was being resurrected every minute

`cain-mr-02` was retired after the 2026-11-15 equivocation incident but its containers were `restart: unless-stopped` and `/usr/local/bin/cain-mr-autoheal.sh` restarted **any** `cain-mr*` node that was not running. Restart counts reached **52 / 64 / 137**. Its replicas competed for memory with the live cluster on 3.4 GB hosts.

**Fix:** an operator freeze list. `cain_mr_autoheal.py` now reads `/etc/cain-mr-autoheal.exclude` (one container prefix per line) and never starts or restarts a match. `cain-mr2-node-` is listed on LAX, MIA and SJC. Restart policy forced to `no` and the containers stopped. The pre-change script is kept as `cain_mr_autoheal.py.pre-e82-20261116` on each host; the old shell script is still at `cain-mr-autoheal.sh.orig`.

**Evidence:** `artifacts/cluster/cain-mr-02-freeze-2026-11-16.json`.

### D2 — The autoheal did not know `cain-mr-03` existed

Its PBFT liveness probe (`pbft_alive`) read only the `mr-01` and `mr-02` deploy records. For `cain-mr3-node-*` it returned `None`, which means "not demonstrably alive" — so an unresponsive-looking node was restarted even when the PBFT API was answering. Added `cain_mr03_deploy_record.json` to `RECORDS` and copied it to `/opt/cain-mr-autoheal/deploy/multi-region/` on each host.

### D3 — A wrong healthcheck restarted a healthy consensus replica

`cain-mr3-node-4` runs with `--network host` and binds `10.88.0.4:29814`, but its baked healthcheck was `curl -f http://localhost:8420/api/v1/proof/health`. That always failed: **failing streak 143**, Docker `unhealthy`, and the autoheal restarted it repeatedly (restart count 22). Every restart is a view-change risk.

**Fix:** recreated the container with the same env, mounts, command and image, and a probe that uses the port the node actually listens on:

```
curl -f http://$CAIN_HOST:$CAIN_PORT/api/v1/proof/health || exit 1
```

Rollback is automatic if the new container does not answer; the previous container is kept stopped as `cain-mr3-node-4-pre-e82-20261116`. Result: `health=healthy`, `restarts=0`.

**Incident during the fix (recorded, not hidden):** stopping node-4 briefly let the previously resurrected `mr2-node-4` take port 29814, so for ~40 seconds the address answered as `cain-mr2-node-4` while the new container could not bind. `mr2` was then stopped and node-4 restarted; the cluster never lost quorum (3/4 remained) and `byzantine_health.py` went to SAFE immediately after. The lesson is the reason D1 and D2 are in this document: a zombie cluster is not just wasted RAM, it is a port and identity collision waiting to happen.

### D4 — One replica kept a view nobody else installed

`node-2` stayed in view 69 and advertised itself as that view's primary while the other three advanced under `node-1` in view 68. It caught up on commits but never converged the view label.

**Root cause:** views only move forward, so a replica *ahead* of the cluster cannot rejoin the lower view. It already held the signed `NEW_VIEW` that installed its view, but only ever returned it as the **reply** to somebody else's `VIEW_CHANGE` for that same view — and nobody in the lower view sends one. The cluster therefore ran at an effective quorum of exactly 3/3.

**Fix (code + deployed):** `anti_entropy_tick` now handles `target_view < self.view`. When f+1 peers report a lower view, the replica re-broadcasts its signed `NEW_VIEW`; peers verify the 2f+1 `VIEW_CHANGE`s and the fixed proposals in `handle_new_view()`. This sends a message, never a vote, so safety is unchanged. Three regression tests cover the pull-up, the rate limit, and the case where no `NEW_VIEW` exists (nothing is invented).

The image was rolled one replica at a time with `byzantine_health.py` required to say `SAFE` between nodes. All four now run `cain-cluster-node:mr-e8df8998f`, `health=healthy`, `restarts=0`, at view 73 with an identical application state hash. Previous containers are kept stopped for rollback (`cain-mr3-node-*-pre-e82b-20261116`).

### D5 — The detector cried wolf on normal lag

`byzantine_health.py` flagged *any* `commit_index` spread as `DEGRADED`. On a live cluster writing ~1/s, a 1–3 commit spread is constant, so the verdict would never be `SAFE` and the alert would be ignored — exactly the failure mode that let today's real degradation sit unnoticed.

**Fix:** `--lag-tolerance` (default 10). Lag beyond tolerance is still `DEGRADED`; the report now carries `lag_tolerance` and `max_commit_spread`. **Safety checks are not relaxed:** `STATE_DIVERGENCE` (same commit index, different application state) is still `UNSAFE` with no tolerance, as are evidence, key and checkpoint checks.

### D6 — Nothing watched the cluster

The verifier existed; no schedule and no alert. Added `scripts/cain42_bft/cluster_health_snapshot.py`, cron every 15 minutes, writing `artifacts/cluster/health/{latest.json,history.jsonl,alerts.jsonl}`. Exit codes 0/1/2, and `UNMEASURED` (exit 3) for a probe that cannot run — never `SAFE`.

### D7 — The public status surface described a different cluster

`/api/v1/cluster/status` reported the gateway's heartbeat membership ring (`cluster-cain-001`, view 0, sequence 0) with no hint that it was not the PBFT cluster. A visitor saw `healthy_nodes: 4` while the verifier said `DEGRADED`.

**Fix (additive, non-breaking):**

- `scope: gateway_membership_only`, `scope_note`, `can_tolerate_byzantine_basis`
- `pbft_verdict`, `pbft_cluster_id`, `pbft_checked_at`, `pbft_age_seconds`
- new `GET /api/v1/cluster/pbft/health` (200 SAFE, 503 otherwise) and `GET /api/v1/cluster/truth` with an explicit `what_this_is_not` list
- a snapshot older than 20 minutes is reported as `STALE`, never as `SAFE`

---

## 3. The evidence plane (the actual next layer)

A hypervisor sits *below* consensus. The layer above is the evidence plane: **Merkle log → signed checkpoint → independent witness quorum**. Before this evolution CAIN had the first two and none of the third.

### 3.1 The live cluster is now the logged cluster

`scripts/cain42_site/build_proof_tlog.py` gained `"cain-mr-03": "hourly-proof-mr03"`, and `hourly_proof.py --cluster mr03` now runs every 30 minutes (`5,35 * * * *`). The log was previously recording only `cain-mr-01` and the **quarantined** `cain-mr-02`.

- origin: `clawx.click/tlog/cain-mr-03`
- checkpoint: `https://clawx.click/evidence/tlog/cain-mr-03/checkpoint.txt`
- metadata: `https://clawx.click/evidence/tlog/logs.json`

### 3.2 The witness client (`scripts/cain42_site/tlog_witness.py`)

Implements the C2SP protocols, not a lookalike:

- `add-checkpoint`: `old <size>\n<consistency proof lines>\n\n<checkpoint>`
- RFC 6962 §2.1.2 consistency proof generation **and** an independent §2.1.4.2 verifier, so the client refuses to send a proof it cannot itself check
- `cosignature/v1` (Ed25519): `cosignature/v1\ntime <ts>\n<origin>\n<size>\n<root>\n`, signature body `keyid(4) || timestamp(8, BE) || sig(64)`
- every returned cosignature is verified against the **pinned** witness vkey before it is stored or appended to the served checkpoint; an unpinned name is rejected
- default is **dry run**; `--send` is required to contact anyone
- tracks the last cosigned size per (witness, origin); an unknown witness state falls back to `old 0`, which is a valid prefix of every tree

### 3.3 The offline verifier (`scripts/cain42_site/verify_tlog_offline.py`)

Imports only the standard library and `cryptography`. Checks the log signature, recomputes the RFC 6962 root from the published leaf index, verifies each witness cosignature against pinned keys, enforces the quorum, and (given a previous checkpoint and proof) checks append-only consistency.

Run against the live log today:

```
PASS log_vkey_is_ed25519_note_key
PASS checkpoint_has_log_signature
PASS log_signature_valid
PASS leaf_count_matches_checkpoint  (3 vs 3)
PASS merkle_root_matches
FAIL independent_witness_quorum  (0 valid cosignature(s) []; required 2)
```

That `FAIL` is the honest state and the point of the next step. The verifier is built so the gap cannot be papered over.

### 3.4 Tests

`tests/test_tlog_witness.py` — **6 passed**:

1. consistency proof round-trips for every `(m, n)` pair in 0..24
2. a tampered proof fails verification
3. end-to-end: a real HTTP witness stub verifies the log's signed note and a consistency proof, returns a cosignature the client verifies and appends; `logs.json` moves to 1
4. a cosignature from an **unpinned** key is rejected and never appended
5. an inconsistent log receives no cosignature
6. the offline verifier exits 0 with a valid cosignature and 1 with a policy that pins a different witness

---

### 3.5 First real cosignature — and why it is not independence

A C2SP witness now runs as `cain-tlog-witness.service` on **MIA** (`10.88.0.3:9443`), a different host and region from the log host. On `POST /add-checkpoint` it verifies the log's signed note against the pinned log vkey, checks an RFC 6962 consistency proof against its own last-seen `(size, root)`, refuses anything but an append-only extension, persists state, and returns a `cosignature/v1` line. The client verifies that line against the pinned witness key before storing it. This is the full protocol across two hosts over the WireGuard mesh.

The checkpoint now carries **1 cosignature and 0 independent cosignatures**. That distinction is enforced, not described:

```
PASS witness_quorum                 (1 valid cosignature; required 1)
FAIL independent_witness_quorum     (0 independent; required 1)
```

The witness is marked `"independent": false` in `artifacts/tlog/witnesses.json` and can never satisfy `quorum_independent`. That is deliberate: it proves the pipeline, holds the last-seen checkpoint outside the log host, and guards against a rewritable log on ATL — but it is the same owner on the same provider account. **A public witness we do not operate is still the only thing that satisfies independence.**

## 4. Live fault evidence

Two runs, both reproducible. Neither is a soak and neither is a Byzantine fault injection.

### 4.1 Live primary failover on `cain-mr-03`

`scripts/cain42_bft/mr03_primary_failover_drill.py` paused the current primary's container for 40 seconds (a pause is a crash/hang fault: the process stops answering entirely).

| Measured | Value |
|---|---|
| Baseline | primary `node-2`, view 81 |
| Survivors | installed view **82** |
| Write during failover | `ALLOW`, sequence **41061** |
| Commit certificate | verified, **3 distinct signers** (`node-1`, `node-3`, `node-4`) |
| Resume | all four converged to view 82, one application state hash |
| Elapsed | **18.9 s** |
| Final verdict | `SAFE` |

The pause is released in a `finally` block, so a failing drill cannot leave a replica stopped. Published:

- https://cainstudio.online/proof/bundle/cluster-drill-live-failover-2026-11-16/live-primary-failover.json
- verifier: `verify_drill_report.py` (no CAIN imports) — **8/8 checks**

### 4.2 Disposable four-node view-change bundle

`pbft_qc_evidence_run.py --commit HEAD` built the image at the current commit, deployed four disposable containers, committed 12 writes in view 0, **killed the view-0 primary**, committed 6 writes in view 1, restarted the old primary and waited for it to catch up.

- 19 decisions × 4 nodes, 1 `VIEW_CHANGE_QC`, 4 authorization certificates.
- `verify_pbft_qc_bundle.py`: **30/30 checks, 152 certificates**, including seven negative controls (forged signature, below quorum, domain separation, different digest, cross-cluster replay, cross-view replay, altered vote).
- Identical decision chain on all four nodes, identical application state hash after the run.
- https://cainstudio.online/proof/bundle/pbft-evolution82-2026-11-16/PBFT_QC_BUNDLE.json

### 4.3 Byzantine equivocation, contained (disposable cluster)

`pbft_byzantine_evidence_run.py` deployed a disposable four-node cluster from this commit with the test-only injection endpoint enabled, committed six warm-up writes in view 0, then set the **view-0 primary** to `equivocate`: it signed and broadcast two conflicting, correctly digest-bound PRE_PREPAREs for the same (view, sequence).

| Measured | Value |
|---|---|
| Honest replicas holding a **PROVEN** equivocation proof | **3 / 3** |
| Quarantined | the primary, on all three |
| View after containment | **1** |
| Writes committed after containment | **6** (honest height 14) |
| Decision-chain head, all honest nodes | `711d699c138e52a6…` (identical) |
| Application state hash, all honest nodes | identical |
| Commit certificates per honest node | 14, contiguous from genesis, ≥3 signers each |
| Verifier | **30/30 checks**, 3 negative controls (tampered QC, proof, evidence chain) |

Published, with all three verifiers:

- https://cainstudio.online/proof/bundle/pbft-byzantine-evidence-2026-11-16/BYZANTINE_BUNDLE.json
- download the three `.py.txt` verifiers and the bundle, then `python3 verify_byzantine_bundle.py BYZANTINE_BUNDLE.json` → **30/30**

**Scope:** disposable four-container cluster on one host, one Byzantine fault (`f=1`). It is **not** the live cluster, not independent failure domains, not more than `f=1`, and not a soak. The live injection endpoint remains disabled (`CAIN_BYZANTINE_ALLOW` unset); the engine is the same build.

### 4.4 What this proves, and what it does not

**Proves:** one stopped replica does not stop the live cluster; it changes view and commits; the commit certificate verifies with a quorum; the resumed replica converges; a killed primary on a disposable cluster produces a verifiable view change and an unbroken decision chain.

**Does not prove:** Byzantine (equivocation) tolerance on the **live** cluster — the live injection endpoint is deliberately disabled (`CAIN_BYZANTINE_ALLOW`), and the 2026-11-15 incident is why; tolerance of a host, provider or network-partition failure; independence of the operators; any multi-day behaviour.

## 5. Files changed

| Path | Change |
|---|---|
| `scripts/cain42_bft/byzantine_health.py` | `--lag-tolerance` (default 10); report `lag_tolerance`, `max_commit_spread`; safety checks unchanged |
| `scripts/cain42_bft/cluster_health_snapshot.py` | **new** — 15-minute probe, state/history/alerts, exit 3 for UNMEASURED |
| `platform-gateway/cain_pbft_engine_33.py` | **D4 fix** — anti-entropy re-broadcasts the NEW_VIEW when f+1 peers are at a lower view |
| `platform-gateway/Dockerfile` | healthcheck probes `$CAIN_HOST:$CAIN_PORT`, not `localhost:8420` |
| `tests/test_cain42_pbft_view_divergence.py` | **new** — 3 regression tests for the stuck-ahead replica |
| `platform-gateway/routers/cluster_truth.py` | **new** — `/api/v1/cluster/pbft/health`, `/api/v1/cluster/truth`, STALE handling |
| `platform-gateway/cluster_api.py` | scope + `pbft_*` mirror fields on `/status` |
| `platform-gateway/main.py` | mount `cluster_truth` |
| `scripts/cain42_site/build_proof_tlog.py` | add `cain-mr-03` |
| `scripts/cain42_site/tlog_witness.py` | **new** — C2SP witness client; `independent` is an explicit policy field |
| `scripts/cain42_site/tlog_witness_server.py` | **new** — C2SP witness **server** (add-checkpoint, persistent last-seen state, cosignature/v1) |
| `scripts/cain42_site/verify_tlog_offline.py` | **new** — standalone verifier; `witness_quorum` and `independent_witness_quorum` are separate checks |
| `scripts/cain42_bft/mr03_primary_failover_drill.py` | **new** — live primary pause, view-change requirement, QC verification, signed report |
| `scripts/cain42_bft/verify_drill_report.py` | **new** — standalone drill-report verifier (8 checks) |
| `tests/test_tlog_witness.py` | **new** — 6 tests |
| `artifacts/tlog/witnesses.json` | **new** — pinned-witness policy (empty; 3 candidates listed, none onboarded) |
| `artifacts/cluster/cain-mr-02-freeze-2026-11-16.json` | **new** — freeze record |
| `platform-gateway/cain_attestation_monitor.py` | export each tenant log once per pass, not once per subject |
| `scripts/ops/cain_gateway_memory_watchdog.sh` | **new** — recycle the gateway before its cgroup throttle (installed at `/usr/local/bin/`, cron every 2 min) |
| `docs/strategy/WITNESS-NETWORK-APPLICATION-2026-11-16.md` | **new** — application draft for a human to send |

Host-level changes (not in git):
- `/etc/cain-mr-autoheal.exclude` = `cain-mr2-node-` on LAX, MIA, SJC
- `/opt/cain-mr-autoheal/scripts/ops/cain_mr_autoheal.py` patched (backup kept)
- `/opt/cain-mr-autoheal/deploy/multi-region/cain_mr03_deploy_record.json` added
- `cain-mr2-node-2/3/4`: `restart=no`, stopped
- `cain-mr3-node-4`: recreated with a correct healthcheck; rollback container kept
- cron: `mr03` proof (30 min), cluster health snapshot (15 min), witness client (hourly, dry-safe with 0 pinned)
- cron: removed `hourly_proof.py --cluster mr02` (backup at `/root/cain-ops/backups/root-crontab-2026-11-16-pre-e82.txt`)

---

## 6. Reproduce

```bash
# cluster verdict
python3 scripts/cain42_bft/byzantine_health.py \
  --nodes http://10.88.0.1:29811,http://10.88.0.2:29812,http://10.88.0.3:29813,http://10.88.0.4:29814

# the same verdict as the gateway serves it
curl -s https://cainstudio.online/api/v1/cluster/pbft/health
curl -s https://cainstudio.online/api/v1/cluster/truth

# log status (expect 1 operator cosignature, 0 independent)
python3 scripts/cain42_site/tlog_witness.py status
python3 scripts/cain42_site/tlog_witness.py verify --cluster cain-mr-03   # exits 1 on independence

# live failover drill (pauses one replica for 40 s; unpauses in a finally block)
python3 scripts/cain42_bft/mr03_primary_failover_drill.py --seconds 40
python3 scripts/cain42_bft/verify_drill_report.py artifacts/cluster/drills/live-primary-failover.json

# offline verification (expect PASS on witness_quorum, FAIL on independent_witness_quorum)
python3 scripts/cain42_site/verify_tlog_offline.py \
  --checkpoint clawx-site/evidence/tlog/cain-mr-03/checkpoint.txt \
  --index clawx-site/evidence/hourly-proof-mr03/index.json \
  --log-vkey "$(python3 -c "import json;print(json.load(open('clawx-site/evidence/tlog/logs.json'))['vkey'])")" \
  --witness-policy artifacts/tlog/witnesses.json

# tests
python3 -m pytest tests/test_tlog_witness.py -q
```

---

## 7. Incidents during this work (recorded, not hidden)

### 6.1 Gateway outage at 22:34 UTC

The public gateway stopped accepting connections for over 30 minutes. Measured while it was down:

- `ss -lnt` on `:8088`: **801 queued connections** (the process was not accepting);
- cgroup `MemoryCurrent` 4.1 GB against `MemoryHigh=4G`, `MemoryMax=6G`;
- `ps` RSS 3.78 GB; py-spy showed the event loop idle while an
  `AttestationLog.export()` was running in a worker thread;
- `systemctl restart` timed out stopping the old process (it could not respond
  to SIGTERM), then came up normally.

**Cause:** the gateway grew to its `MemoryHigh` ceiling. `MemoryHigh` **throttles**; it does not recycle, and the process never reached `MemoryMax`, so `Restart=always` never fired. This is a pre-existing unbounded-growth defect, not the new routes: the access log shows **4** requests to `/api/v1/cluster/pbft/health` and **0** with `refresh=1`.

**Fixed/mitigated in this batch:**

- `cain_attestation_monitor.run_once` no longer calls `rt.log.export()` inside the per-subject loop. It was re-reading and re-parsing every row (14,734 rows × 32 subjects) every 10 minutes in a thread sharing the process with the event loop. Now one export per tenant, indexed by subject. Tests: 7 pass.
- `scripts/ops/cain_gateway_memory_watchdog.sh` (installed at `/usr/local/bin/`, cron every 2 minutes) restarts the service when **anonymous** memory exceeds 2.5 GB — below the throttle point — while it can still exit cleanly, at most once per 15 minutes. It reads `anon` from the cgroup's `memory.stat`, not `MemoryCurrent`, because the latter is dominated by reclaimable page cache (measured: anon 331 MB vs file cache 2.83 GB vs current 3.17 GB). `--check` prints the decision without acting.

**Not fixed:** the underlying growth. The process is the revenue path and the leak is still open. Until it is found, expect the watchdog to recycle it; each recycle is a ~2 minute 502 window and is logged to `/var/log/cain-gw-watchdog.log`.

**Follow-up measurement (23:05 UTC).** 200 synthetic `GET /` requests raised RSS by 8.4 MB (42 KB/request); the next 300 raised it by 0.6 MB (1.9 KB/request). That is the bounded 64 MB HTML rewrite cache filling, then going flat — not a per-request leak. After 11 minutes under live traffic the process held **585 MB RSS / 1.46 GB cgroup**, down from 3.78 GB at the outage. The 4.1 GB spike is therefore more consistent with a transient background allocation (the attestation export was the largest known consumer) than with steady growth. The watchdog stays as a guard until a spike is reproduced under observation.

### 6.2 Nothing else changed in production

No Vultr instances were created, destroyed or resized. The only DNS/TLS-facing change is the new read-only JSON routes and the served checkpoint for `cain-mr-03`.

## 8. Still open

| Item | Why it is open | Next action |
|---|---|---|
| Independent witness cosignatures | Witness Network onboarding requires a human email; production list is not open yet | send `WITNESS-NETWORK-APPLICATION-2026-11-16.md` |
| Divergence **observed live under a forced split** | The pull-up path is unit-tested and deployed, but no one has partitioned a replica into a higher view on the live cluster to watch it converge | run the fault drill during the next soak; record the `re-broadcast NEW_VIEW` action |
| Byzantine fault **on the live cluster** | Deliberately not injected: the live endpoint is disabled after the 2026-11-15 incident; the disposable run proves the mechanism | only on a throwaway cluster, never on `cain-mr-03` |
| Hardware root of trust | No TEE on Vultr; deferred until revenue | one SEV-SNP/TDX confidential VM for the signer only |
| 72 h soak | Not run; the 2026-11-15 run failed and the 2026-11-16 run stopped at 1.636 h | start after a stable week |
| Fault-injection result | `can_tolerate_byzantine` is still a membership count | run the partition/kill drill and publish it |
| Retired cluster disk | rollback containers, `mr2` WALs, 9.5 GB free on LAX, 90% on SJC | retention pass after a stable soak |
| Gateway unbounded growth | The process reached its 4 GB `MemoryHigh` and froze (22:34 UTC); the attestation-monitor hot spot is fixed but the growth is not | profile anon memory per request; watchdog recycles at 2.5 GB anon meanwhile |
| Third-party audit | None | owner backlog |

---

## 9. Honesty invariants

- `SAFE` is the cluster's **own** cross-node verdict, with keys agreed across the cluster. It is not independent, not an audit, and not a fault-injection result. It is also a **safety** verdict: it does not mean all four replicas signed the last certificate. A PBFT quorum is 3 of 4, and in a geo-distributed cluster the last COMMIT legitimately misses the certificate. The hourly proof reports that separately as `MINIMUM_QUORUM` (normal) versus `DEGRADED_AT_MINIMUM_QUORUM` (the missing signer is also behind, unreachable, or in another view).
- **0 independent witnesses today.** There is **1 operator-operated cosignature**. Pages must not say "cosigned by an independent party", "independently verified" or "notarized" for this log until a witness we do not operate has cosigned a checkpoint and `independent_witness_quorum` passes.
- The live fault drill paused a container. A pause is a crash/hang fault, not a Byzantine fault. The Byzantine evidence comes from a **separate disposable cluster**; the live cluster has never been injected, and `can_tolerate_byzantine` on the live API remains a membership count.
- A witness checks append-only consistency, not truth. It does not make an entry correct.
- The cluster is still operated by one person on one provider account. Consolidating four generations into one improved operations; it did not create independence.
- `cain-mr-02` remains quarantined and its evidence is preserved. Today's action stopped it; it did not resolve the safety incident.
- The team is Vincent Noriega (founder), Lena Noriega and Monica Diaz.
