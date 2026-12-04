# IOCP-1 — the intelligence operations control plane

**Verdict: `OPERATIONAL_CONTROL_PLANE_VERIFIED`** · OMEGA-000000944 (ALLOWED)
**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL** · external review: NOT OBTAINED

## Why this study exists

The forensic baseline found four standing bottlenecks in `artifacts/state/CAIN42_INTELLIGENCE_STATE.json`:

1. no external reviewer for any line; 2. most capability evidence is constructed and single-host;
3. third-order RSI is not established; **4. "capabilities are registered, but only a handful are
activated in operational paths"**.

Other sessions are attacking 1-3 (GENESIS-1, IFI-1, COE-1, ILP-1). IOCP-1 attacks **4** and the
mission's measurement requirement (five indicators, no composite score), because a capability that
cannot be *operated* and *measured* is not part of an organism.

## What was built

`cain/control_plane/` — a real operations layer, not a document:

| module | role |
|---|---|
| `journal.py` | append-only SQLite journal; every entry canonical-JSON, SHA-256 chained, Ed25519-signed; serialized read-prev/insert |
| `permits.py` | intent-level permits: Ed25519 over a statement scoped to `tenant + capability + tool + argument digest + principal`, expiring, nonce-unique, single-use, with a durable revocation table |
| `registry.py` | activation registry: binds a capability to a sealed evidence file **by SHA-256**, records seal + Merkle root, refuses anything not `OPERATIONAL` |
| `dispatch.py` | the only place an adapter runs: registry gate → permit consume → **production** `MCPTransparentInterceptor` → **production** single-use JIT → adapter → journal |
| `adapters.py` | three sealed capabilities (ACX 880 surface normalizer, ORG-2 936 unit conversion, CAPA 877 DPLL rule); labels never enter the dispatcher |
| `kpi.py` | the five indicators, recomputed from named inputs, each citing a sealed file + SHA-256, **no composite score** |
| `objectives.py` | deterministic agenda over measured limitations; declared weights, declared bias, falsifier per objective |
| `serve.py` | loopback HTTP service (`/health`, `/status`, `/kpis`, `/objectives`, token-gated `POST /dispatch`) |
| `restart_worker.py`, `redispatch.py` | SIGKILL mid-append drill; second-OS-process parity |
| `verify_iocp_offline.py` | standalone auditor, imports no CAIN code, 33 checks |

## What was executed (one run, two committed salts)

| | |
|---|---|
| tasks dispatched | 36 (2 salts × 18) across 3 capabilities; 35 correct |
| parity, in-process | 36/36 exact |
| parity, separate OS process | 6/6 |
| refusal classes | 7 × 2 salts: NO_PERMIT, EXPIRED, ARG_MISMATCH, REPLAY, PRINCIPAL_REVOKED, NOT_OPERATIONAL, UNKNOWN |
| effects on refused paths | **0** |
| journal | 61 signed, chained entries |
| restart | SIGKILL after 12 appends; chain valid; pre-kill permit replay refused; dispatch resumed |
| authority probes | 3/3 refused (evidence-hash tamper, journal entry used as permit, memory-authority text absent) |
| model calls / money | 0 / $0 |

Six hypotheses H1-H6 all pass. Verdict `OPERATIONAL_CONTROL_PLANE_VERIFIED`.

## The five indicators (KPI1-KPI5)

| id | value | source |
|---|---|---|
| KPI1 improver effectiveness | 0.23055555 | META-1 (937): final minus frozen, 3 lineages |
| KPI2 recursive research productivity | 0.33333333 | ORG-2 (936) RSI-1: held-out gain per generation |
| KPI3 inheritance and reproduction | 1.0 | ORG-2 cross-campaign imports 4/4 |
| KPI4 generalization | 0.5125 | META-1 transfer vs non-transferring baseline |
| KPI5 recursive compounding | 1 | one replicated meta-step; the plateau is the finding |

The agenda ranks 6 objectives; **O2 (real labelled work on two domains)** ranks first, **O1 (break the
one-step plateau without hand-written ladders)** second. External review ranks low by the policy and is
flagged `blocked_on_external` rather than dropped.

## Honest limits

* three capabilities from constructed or benchmark microcosms; not customer workloads;
* the offline reference and the governed path share in-process code — parity tests the wrapper;
* the second process is the same host and administrator; the service is loopback-only and **not
  mounted on any public host**;
* the indicators are read from the same team's sealed records; no external reviewer;
* one run; no repeated-run variance is claimed;
* **D1:** the preregistration was written after the first successful run (the measurement-layer bugs
  that were fixed are listed in `PREREGISTRATION.json`); no threshold, task, salt, hypothesis or
  capability changed.

## Reproduce

```bash
python3 scripts/evolution_iocp/run.py          # sealed run -> artifacts/iocp/
python3 scripts/evolution_iocp/finalize.py     # bundle + self-verify (33/33)
python3 artifacts/iocp/bundle/verify_iocp_offline.py artifacts/iocp/bundle
```

Published: `/iocp.html`, `/iocp-snapshot.json` on cainstudio.online, mcpgate.online, clawx.click,
Hugging Face; bundle `clawx.click/evidence/iocp-intelligence-operations-2026-11-29/`; claim `C-IOCP`.

## Next

1. **O3** raise operational activation coverage beyond 3 capabilities, starting with the adapters that
   have deterministic, label-free outputs;
2. **O2** run the same parity harness on a real labelled corpus;
3. **O1** is the scientific question other sessions are testing; IOCP-1 supplies the *delivery and
   measurement* plumbing those tests need — a dispatched, refused, journalled and measured path.
