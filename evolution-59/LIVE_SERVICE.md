# E59 live physical-authority service

**Status (2026-11-13): deployed and verified on both gateway instances behind Traefik.**
This is a real service with persistent state, real Ed25519 signatures and real refusals. It is **not** a robot
controller, **not** hardware-attested, and **not** a safety certification.

- Code: `cain/physical_fabric/live.py` (state machine), `cain/physical_fabric/sensors.py` (sensor trust),
  `platform-gateway/routers/physical_fabric_live.py` (HTTP), `platform-gateway/routers/physical_offline_verify.py`
  (standalone verifier).
- State: `platform-gateway/data/physical_fabric.db` (SQLite, WAL) and `physical_fabric.key` (Ed25519, `0600`).
- Deployment: `cain-platform-gateway.service` (`:8088`) and `cain-platform-gateway-green.service` (`:8098`), both
  mounted in `platform-gateway/main.py`.
- Live: `https://cainstudio.online/api/v1/physical/status` (also via `clawx.click`).

## What the service decides

It issues **authority to attempt an exact operation**, bound to the agent, asset, command, trajectory, envelope,
world state, policy, nonce, sequence and revocation epoch. It never actuates hardware. An enrolled adapter must
consume the permit at its own execution boundary; the receipt is what the adapter may act on.

Two asset classes:

| class | sensors | permit |
|---|---|---|
| `safety_relevant=false` (software operations) | software keys allowed, labelled `SOFTWARE_ASSERTION` | issued with a fresh fused world state |
| `safety_relevant=true` (physical actuation) | every contributing sensor must be `OBSERVED` **and** operator-verified hardware attestation | **refused** on this host: `NO_VERIFIED_HARDWARE_ATTESTATION` |

The refusal is the correct live behaviour. No hardware attestation has been verified, so the service cannot honestly
issue a physical permit.

## Endpoints

| method | path | auth | purpose |
|---|---|---|---|
| GET | `/api/v1/physical/status` | public | mode, public key, epoch, counts, explicit limits |
| GET | `/api/v1/physical/keys` | public | issuer public key and signature domains |
| POST | `/assets` | operator | enroll an asset; `safety_relevant` chooses the strict path |
| POST | `/agents` | operator | enroll agent key + envelope (+ parent for attenuation) |
| POST | `/adapters` | operator | enroll the execution-boundary key |
| POST | `/sensors` | operator | register sensor identity, calibration, attestation claim |
| POST | `/sensors/{id}/verify-attestation` | operator | record verified hardware evidence (required for physical) |
| POST | `/observations` | sensor signature | ingest one signed observation |
| POST | `/world/fuse` | public | fuse fresh observations into a versioned, signed world state |
| POST | `/permits` | agent signature | request a permit bound to a world version |
| POST | `/permits/{id}/consume` | adapter signature | single-use consumption + signed dispatch receipt |
| POST | `/revocations` | operator | epoch increment; agent/permit revocation |
| GET | `/permits/{id}/evidence` | public | signed evidence bundle |
| POST | `/evidence/verify` | public | in-process verification |
| GET | `/offline_verify.py` | public | standalone verifier source (no CAIN imports) |

Operator auth is `X-Gateway-Admin-Key` (`GATEWAY_ADMIN_KEY`). Permit and observation writes are signature-gated by
enrolled keys; there is no anonymous authority minting.

## Enforced bindings

The permit body carries: `command_digest`, `trajectory_digest`, `world_digest`, `world_version`, `world_snapshot`,
`envelope_digest`, `capability_digest`, `authority_digest`, `policy_digest`, `nonce`, `sequence`, `revocation_epoch`,
`issued_at`, `expires_at`, `attestation_verified`, `safety_relevant`. Consumption re-checks all of them and:

- refuses replay (`PERMIT_REPLAY`), expiry, revocation, sequence regression, command substitution;
- re-runs the envelope/trajectory or generic parameter checks at commit time;
- rejects a stale world (`WORLD_STATE_STALE_AT_COMMIT`);
- rejects material drift beyond the bound tolerance (`WORLD_DRIFT_EXCEEDS_TOLERANCE`), while allowing a change inside
  the tolerance;
- marks the nonce used inside `BEGIN IMMEDIATE` before returning a receipt.

## Sensor trust

`cain/physical_fabric/sensors.py` and the persistent live path implement: sensor identity, kind/unit/asset binding,
calibration id + expiry, monotonic sequence (replay/regression refused), dropout accounting, freshness and
future-timestamp refusal, clock-drift detection from device-vs-registry offsets, confidence intervals, stuck-sensor
detection, redundant cross-sensor agreement, per-sensor hash-chained provenance, attestation classes
(`SOFTWARE_ASSERTION` < `VIRTUAL_HARDWARE` < `PHYSICAL_HARDWARE` < `INDEPENDENT_HARDWARE`), and versioned fused world
states. A hardware class without an operator verification is never treated as verified.

A valid signature proves **provenance and integrity**, not that the measurement is physically correct. Nothing here
can detect a correctly-signed lie.

## Verification (run 2026-11-13)

```
python3 scripts/evolution59/live_proof.py
```

Result: **22/22 checks passed against `https://cainstudio.online`**, artifact
`artifacts/evolution-59/live/live_proof.json`. It enrolls an asset/agent/adapter/two sensors, ingests signed
observations, refuses a replayed observation, fuses a world state, issues a permit, refuses a substituted command,
consumes once, refuses replay, exports a bundle, verifies it offline with a pinned key, detects a tampered bundle,
publishes a revocation that refuses the next permit, and gets the live `NO_VERIFIED_HARDWARE_ATTESTATION` refusal for a
safety-relevant asset.

Unit/integration tests (no hardware):

```
python3 -m pytest -q tests/test_evolution59_live.py tests/test_evolution59_live_api.py \
    tests/test_evolution59_sensors.py tests/test_evolution59_watchdog.py tests/test_evolution59_uav.py
```

## Limits

- No hardware attestation verifier is connected; `attestation_verified` is an operator assertion.
- The operator key is a single shared secret, not quorum-controlled.
- No rate limiting on signature-gated endpoints; the event log has no retention policy.
- Both gateway instances share one SQLite file (WAL); this is a single-host deployment.
- No independent observer and no third-party audit.
- The service governs authority, not physical safety; domain safety controllers remain independent.
