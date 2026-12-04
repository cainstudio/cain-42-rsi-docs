# Evolution 68 — Governed Workforce Fabric

This document describes the E68 fabric extension that sits on top of the E67 fleet path. It is the execution and
evidence layer for large, diverse, long-running agent swarms. It adds no new CAIN moat: it extends Moats 1–7 with a
distributed runtime that enforces them at every operation.

**Doctrine**

```
AGENT PROPOSES -> CAIN DECIDES -> MCPGATE ENFORCES -> WORKER EXECUTES -> INDEPENDENT AGENT VERIFIES -> CLAWX PRESERVES
NO AUTHORIZATION -> NO EXECUTION
NO VERIFICATION  -> NO CLAIM OF SUCCESS
NO EVIDENCE      -> NO PROOF
```

## 1. Topology

```
coordinator (authority, durable SQLite, mission engine, provider bridge, AETHER-33 memory)
   |  unix socket (local) or TCP/TLS with pinned coordinator key (remote)
node agent (one per host; no authority; host key pinned by an operator)
   |  unix socket, one per worker
zygote (pre-imported, forked per worker; uid/netns/rlimits when root)
   |
worker process (own identity key, credential, attenuated grant, per-operation ticket)
```

The node can kill and relay. It cannot issue, widen, renew or sign authority. A worker generates its own Ed25519
identity key inside its process; the private key never leaves it.

## 2. Authority chain for one operation

1. **Mission** exists in state `RUNNING` with a spec digest, deadline, budget and declared workforce.
2. **Plan**: the coordinator creates a worker row and a signed, attenuated grant
   (`capability set`, `side-effect classes`, `max_ops`, `expiry`, `depth`, parent grant digest).
3. **Enrollment**: the worker signs `ENROLL` with its own key. The coordinator checks that a plan exists for that
   worker, that the host is pinned and that mission/role match. It then issues a credential binding worker id, public
   key, host, role and mission. Registration alone grants nothing.
4. **Per-operation decision**: for each task and attempt the coordinator re-checks mission state, grant signature,
   expiry, worker binding, capability, side-effect class, operation budget, replay nonce, host trust and credential.
   Only `ALLOW` produces a short-lived ticket signed for exactly `{task, attempt, worker, grant, operation,
   capability, side-effect, params digest}`.
5. **Worker re-verification**: the worker independently verifies the credential, grant, ticket, task binding,
   parameter digest, expiry, replay and allowlisted operation before running anything.
6. **Result**: the worker signs the result with its identity key. The coordinator verifies the signature, ticket
   binding, task lease and artifact digest before accepting it. A duplicate result is recorded and ignored.

Any exception while deciding is `ERROR`, never `ALLOW`.

## 3. Diverse fields and collaboration

`field` is a first-class attribute of an agent, task and credential. A mission may span any number of fields
(linguistics, security, biology, law, medicine, economics, materials, climate, education, ethics, physics,
chemistry in the measured runs). Tasks declare dependencies across fields, so a mission can require a finding in
one field before work begins in another.

When `cross_field_verification` is set, the verifier must be a **different agent in a different field from the
producer**. The dispatcher excludes the producer's field, and the coordinator refuses to mark the verification
passed if the fields match. Evidence records the producer field, verifier field and the edge.

A worker may propose child work through `delegate_split`. The coordinator accepts a proposal only if its capability
and side-effect class are a subset of the proposer's grant, the operation is allowlisted, and the mission's
`max_children_per_task` / `max_agents` bounds are respected. A child worker receives an attenuated grant derived
from the parent grant; expansion is refused.

## 4. Durable missions and recovery

Mission state, tasks, dependencies, attempts, leases, tickets, decisions, results, verifications, model calls,
memory events and the hash-chained event log are persisted in SQLite (WAL) before use. Checkpoints record the task
state digest and event head.

- **Worker death**: heartbeat timeout or process exit requeues the leased task (bounded by `max_attempts`), and a
  replacement is provisioned only while the mission's declared workforce is below its declared size.
- **Lease expiry**: the monitor requeues the task; the old worker's late result is refused because its ticket is
  stale.
- **Coordinator restart**: workers are marked dead, leased/running tasks return to `PENDING`, ready tasks are
  promoted, and `ensure_workforce` re-provisions the declared count. The mission continues.
- **Stall / deadline**: a mission with no progress for `stall_s` records an escalation; a mission past its deadline
  becomes `ESCALATED`. No infinite loop or unbounded spawning exists: task count, agents, children, model calls,
  cost and operation budgets are all bounded.

Host reboot recovery is **not implemented** (gate G019 BLOCKED).

## 5. Independent verification

Every `EXECUTE` task must produce a verification record before a mission can be `COMPLETED`.

- Deterministic operations are **recomputed** by a different worker; the coordinator compares the verifier's signed
  artifact digest with the producer's. Equal digests and different identities are required.
- Model output is validated deterministically (`validate_json`: parse, required keys, length, item counts) by a
  different-field worker. This checks structure, not semantic truth; the limitation is recorded.
- The verification record includes a coordinator receipt signed with `cain68.verification.record.v1`.

A producer can never verify itself. A mission with any failed, blocked or unverified task is not `COMPLETED`.

## 6. AETHER-33 governed memory

The coordinator hosts AETHER-33 (deterministic BM25, no model, no network). Each mission/tenant has isolated
spaces. Workers request memory through a ticket-bound `MEMORY_REQUEST`; the coordinator returns hits with
`grants_authority:false` and `authority_effect:"none"`. Verified work is written back with a source tag; injection
patterns are quarantined by AETHER-33 and never recalled. Memory is data: it cannot create a task, grant, ticket or
permission.

## 6b. Agentic 75 work units

Any DELIVERABLE Agentic 75 SKU can run as a governed `a75_task` (capability `A75`). The worker sends a ticket-bound
`A75_REQUEST`; the coordinator runs the real engine (`cain_agentic_products.deliver.deliver`) and returns the
outcome; the worker signs it; a different-field worker re-executes the same SKU. Verification compares a
deterministic outcome projection (engine, verdict status/reasons, scenario outcomes) with timestamps, hashes,
signatures and attestation ids removed. Executed: seven SKUs across seven product bundles, 14/14 verified, 7/7
cross-field, evidence VERIFIED. See `AGENTIC75_WORKFORCE.md`.

## 7. Provider-independent model execution

Adapters: OpenAI-compatible, Anthropic, Google Gemini, Hugging Face router, local Ollama. Configuration is by
environment variable; keys are read only to set a header and are never logged, returned or written to evidence.
Requests carry explicit provider/model identity, timeouts, retries, rate-limit handling, token and cost accounting,
structured-output validation and tool-call capture.

The worker sends a signed `MODEL_REQUEST` tied to its task ticket. The coordinator checks the ticket, mission state
and model budget, calls the provider, records the call (provider, model, execution class, tokens, cost, latency,
request/response digests, status) and returns the text. The model's output is data. It is never executed and never
authority; an independent worker validates it.

A **real local open-weight model** (`HuggingFaceTB/SmolLM2-135M-Instruct`, transformers on CPU, no network, no key)
completed a governed mission: `execution_class = REAL_PROVIDER`, token counts recorded, output validated by a
different-field worker, evidence v5 VERIFIED (`artifacts/e68/local-model-workforce.json`). Remote OpenAI / Anthropic /
Gemini / Hugging Face APIs remain **BLOCKED** (no credentials). The adapters are also exercised against a labelled
`LOCAL_HTTP_TEST` stub; a no-provider mission fails closed with a `BLOCKED` model call. The local model is 135M
parameters, not a frontier model; cost is 0 because nothing is billed.

## 8. Evidence bundle v5

`cain68.mission.evidence.bundle.v5` contains: manifest (counts, field list, cross-field verified, event entry/head,
authority public keys, file digests, Ed25519 signature), mission, tasks, agents, grants, decisions, tickets, results,
verifications, model calls, memory events, fields/edges, event slice, artifacts (content-addressed), the standalone
verifier and a README.

`scripts/evolution68/verify_e68_offline.py` imports only the standard library and `cryptography`. It re-checks:
manifest signature, every file and artifact digest, grant and ticket signatures, result signatures and ticket
bindings, an `ALLOW` decision for every executed task, verification independence and recompute equality, no
self-verification, the event chain, provider execution classes and secret leakage, endurance labels, anchoring
honesty, field accounting and the mission determination. It does not contact the coordinator or ClawX.

**Trust assumption:** the bundle is signed by the operator authority key embedded in the manifest. Pin that key out
of band to trust it. A local bundle is not externally anchored.

## 9. ClawX

`cain_workforce/clawx_store.py` is a durable local evidence read model: SQLite index + content-addressed objects,
tenant-scoped rows, per-mission hash-chained events, bundle index, retention, idempotent ingestion. ClawX routes
(`/api/workforce/*`, `/workforce.html`) are read-only projections; the signed bundle remains authoritative. Public
access is flag-gated. Local-only storage is **not** off-host durability.

## 10. Measured results (2026-11-13, this host: 8 vCPU, 30 GB)

| Workers | Fields | Work tasks | Verified tasks | Startup | Wall | PSS | Evidence |
|---|---|---|---|---|---|---|---|
| 100 | 10 | 100 | 200 | 1.2 s | 4.8 s | 463 MB | offline VERIFIED |
| 250 | 12 | 250 | 500 | — | 28.3 s | 1,129 MB | offline VERIFIED |
| 500 | 12 | 500 | 1,000 | 41.4 s | 49.4 s | 2,224 MB | offline VERIFIED |
| 1,000 | 12 | 1,000 | 2,000 | 122.2 s | 192.3 s | 4,444 MB | offline VERIFIED |

A 12-field text mission (`scripts/evolution68/text_workforce.py`) ran 120 tasks (entity extraction, classification,
extractive summarization), 240/240 verified, 120/120 cross-field, evidence VERIFIED, 5.4 s. These are deterministic
text operations, not model inference.

A real two-host mission (this host + `45.76.169.191` over an SSH remote port forward) ran 2 local + 2 remote
workers: 12/12 tasks verified, 6/6 cross-field, evidence VERIFIED, 6.6 s. The second host is a different machine in
the same administrative domain; this is not independent infrastructure.

All workers are real OS processes forked from a pre-loaded zygote. Tasks are deterministic text operations; they are
**not** model inference. Summed RSS is misleading at scale (copy-on-write pages are double-counted); PSS is reported.

The separate E67-fleet path (pre-fork, `cain/aos/fleet.py`) independently measured 250/500/1,000 workers with
0 failures and 5.56–6.76 aggregate worker-hours in a 1,000-worker endurance run.

## 11. What is not claimed

- No real model provider call in this environment. Live provider execution BLOCKED.
- 5,000 real workers BLOCKED by memory on this host.
- 1,000 / 10,000 aggregate worker-hours are targets, not achievements unless a run record says so. No virtual clock.
- Host reboot recovery BLOCKED; E62 issuer registry PARTIAL; off-host anchoring PARTIAL (same admin domain);
  third-party audit none; ClawX public API not deployed.
- Deterministic worker operations are real work but not LLM reasoning.
