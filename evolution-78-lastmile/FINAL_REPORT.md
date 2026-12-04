# E78-L — Last-Mile Evidence Closure

**Entity:** FIRME AI CORPORATION  
**Project:** CAIN-42 / CAIN AOS / Agentic75  
**Branch:** `evolution-78`  
**Baseline:** E77 final `492daa1dceaa57cacef6bf7e5f7eb3718ca66bc3`  
**Scope:** close the E77 gaps that are closable on this host. No new moat, no new authority path.

## The honest result

**Grade: C+ (6.92 / 10). A is not awarded. Production release remains BLOCKED.**

E78-L moved four measured blockers and failed to move three because they require resources
this session does not have. It did **not** relabel a blocked capability as present.

| E77 blocker | E78-L result | Status |
|---|---|---|
| No cross-host task execution | Real remote process on `45.76.169.191`, signed grant + single-use ticket, remote signature verified, independent digest recomputed | **CLOSED** |
| No network-partition test | Blackhole route induced; task rejected fail-closed; route removed; task recovered | **CLOSED** |
| No 1-hour actual campaign | Real 3,600-second wall-clock campaign, hash-chained checkpoints, independently re-executed tasks | **CLOSED** |
| Evidence key not pinned | Ed25519 trust anchor, verifier requires the pinned fingerprint and fails closed when absent or mismatched | **PARTIAL** (pinned locally; operator must publish out of band) |
| Off-host anchor mutable | `chattr +a` append-only file on the replica, digest read back; evidence root also recorded in Sigstore's public Rekor log | **PARTIAL+** (public log entry, but no independent witness cosignature) |
| No live cloud provider call | Anthropic API reachable (HTTP 200 discovery); inference refused with HTTP 400 "credit balance is too low" | **BLOCKED_BILLING** |
| No third-party audit | Not performed | **BLOCKED** |
| ClawX not deployed | Not deployed (deployment prohibited by the E78 manifest) | **BLOCKED** |
| No 6/24/72/168-hour endurance | 1 hour only | **NOT RUN** |
| No hardware isolation | `/dev/kvm` absent; bwrap is namespace isolation, not hardware | **BLOCKED** |

## Measured in this build

### Cross-host governed task

- Remote host: `45.76.169.191` (hostname `vultr`), development replica.
- Coordinator signs a grant and a **single-use** ticket bound to the payload SHA-256.
- Remote worker verifies both signatures, expiry, capability and parameter binding, then
  refuses a second use of the same ticket: `REPLAY_REFUSED`.
- Remote result signed with the worker key; coordinator verifies the signature and
  independently recomputes the digest. Both digests: `777f3fbb…de97e`.
- Transport latency: **883 ms**.
- Worker key is pinned trust-on-first-use (`9e9bb952…29f4c`); it is **not** an independent
  trust domain.

### Induced partition

- Method: `ip route add blackhole 45.76.169.191/32`.
- The governed task failed with no accepted result (`accepted_while_partitioned: false`).
- Route removed; recovery task passed; `route_removed: true`.
- This is a one-way host-network partition drill, not a Byzantine partition test.

### One-hour endurance

- Clock: **ACTUAL_WALL_CLOCK** (no virtual clock).
- Duration: **3,600.043 s actual wall clock**, **3,578 tasks independently verified**,
  **0 task failures**, **59 hash-chained checkpoints**, chain valid.
- Each task executes a real Agentic75 engine and is re-executed by a **distinct verifier
  identity**. Results are not accepted on a self-declared success flag.
- Checkpoints every 60 s form a SHA-256 chain; the verifier recomputes the chain.
- 6/24/72/168-hour campaigns are **not** claimed.

### Public transparency log

- The evidence root is signed with a dedicated ECDSA P-256 key and submitted to
  **Sigstore's public Rekor log** as a `hashedrekord` entry.
- The build fetches the entry back and confirms the stored body matches.
- UUID `108e9186e8c5677aa701923c8daf242f4f9c822fee81e6744c5dca85afed75e0a0d6712d6d8354b3`,
  log index `3890934429`, integrated time `1794705872`; online read-back matched.
- This is a public timestamp, not an audit and not a correctness proof. No independent
  witness cosigned it.

### Cloud model

- Provider discovery: HTTP **200**; models include `claude-opus-5-5`.
- Six governed attempts, zero tokens billed.
- Error: `400 invalid_request_error — Your credit balance is too low to access the Anthropic API`.
- Execution class: **`BLOCKED_BILLING`**. No cloud model output exists in this evidence.
- The local SmolLM2-135M result remains the only model execution in the lineage (E77).

## Why A was not awarded and cannot be self-awarded

An A on this scorecard requires, at minimum:

1. **A third-party security audit.** The authors of the code cannot certify the code. No
   audit report exists.
2. **A funded model provider.** The credential is valid but has no credit. A real cloud
   model mission needs a funded key; a 400 response is not a model call.
3. **Deployment.** The E78 coordination manifest prohibits production changes. ClawX is a
   local backend, not a deployed service.
4. **A genuine trust domain.** The evidence root is now in Sigstore's public Rekor log and
   in an append-only file, but both are controlled by the same operator and no independent
   witness cosigned the entry.
5. **Long endurance.** One hour is not six hours, one day, or one week.

Awarding an A by editing a scorecard would violate the project's core rule: *do not claim a
capability the evidence does not support*. The verifier enforces this: it returns failure
if the grade is A without A evidence.

## What did change

- The distributed dimension moved from **C (5.0)** to **B- (7.5)**: real cross-host task,
  replay refusal, induced partition and recovery.
- The evidence dimension moved from **B- (7.5)** to **B+ (8.5)**: pinned anchor, append-only
  remote log, 17-field record, standalone verifier with a fail-closed pin.
- Reliability and release readiness each moved modestly; model intelligence did not move
  because the provider refused inference.
- Composite: **6.58 → 6.92** (`C+`).

The remaining distance to A is **not a coding problem**. It is procurement, audit,
deployment authorization and wall-clock time.

## Evidence

- `artifacts/e78-lastmile/bundle/` — signed bundle, no private keys.
- `artifacts/e78-lastmile/rekor_anchor.json` — public Rekor UUID, log index and integrated time.
- `artifacts/e78-lastmile/offline_verification_result.json` — verifier output.
- Trust-anchor fingerprint: `4b1dc66d0d5620a31f3215829f44db282da583b3ea1c22eddb659b62f60ed861`.
- Verify:
  `python3 source/scripts/evolution78_lastmile/verify_e78_offline.py . --pinned-fingerprint <published fingerprint>`

A missing or wrong fingerprint exits non-zero. A 5-second campaign labelled as one hour
fails the `endurance_really_one_hour` check.
