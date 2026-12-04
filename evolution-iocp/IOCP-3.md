# IOCP-3 — a governed, budgeted, crash-resumable research campaign

**Verdict: `GOVERNED_CAMPAIGN_VERIFIED`** · OMEGA-000000956 (ALLOWED) · 21/21 offline checks
**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL** · external review: NOT OBTAINED

## Question

Every prior campaign ran its experiments outside the control plane. IOCP-3 asks whether a real
improvement loop can run **inside** it: each experiment reserves budget atomically, carries an
Ed25519 intent permit, passes the production MCPGate boundary, consumes a single-use JIT
capability and lands in a signed journal — and whether that changes the scientific outcome.

## Design

Operator-set selection for CLADDER reading (7 candidate normaliser sets; 3 rounds: 7×280, 3×24,
2×24 = **2,080 evaluations**). Arms:

| arm | what it measures |
|---|---|
| governed (cap 2,080) | the loop through permit + MCPGate + JIT + journal |
| ungoverned control | the identical loop computed directly |
| half budget (cap 1,200) | does a hard cap hold exactly, and what does it cost? |
| SIGKILL then resume | durability: kill after 150 experiments, reopen, finish |

## Result

| | value |
|---|---|
| governed promoted / control promoted | **FULL / FULL** |
| evaluations | **2,080** (identical in both arms) |
| half-budget arm | spent **1,200 / 1,200**, **880** typed refusals, **0** overruns |
| SIGKILL drill | killed after **150**; resumed to **FULL**; **0** duplicate experiments |
| journal | **4,160** signed entries (2,080 dispatch + 2,080 experiment) |
| latency | p50 **7.85 ms**, p95 ~14 ms per governed experiment |
| held-out `unseen_b` | BASE 0.586, FULL 0.881, promoted FULL 0.881 |
| cost | $0, 0 model calls, 102 s |

H1-H5 all pass → `GOVERNED_CAMPAIGN_VERIFIED`. **This is an operations result, not a new RSI
result:** governance preserved the scientific outcome exactly (same winner, same count), enforced
the budget to the unit, and survived a kill without duplicating work.

## D1 (disclosed, and instructive)

Two measurement defects were found by the study's own parity check and fixed before the sealed run:

1. the ACX adapter used `task.get("ops") or ACX_OPS`, so the **empty** operator list (BASE arm)
   silently ran the full normaliser and every arm tied — a wrapper bug that would have produced a
   false "all operators equal" finding;
2. the ungoverned control applied its survivor cap one round late, so its per-arm row counts
   differed from the governed arm.

Both are preserved in `artifacts/iocp3/v1` and `v2`. No threshold, salt, candidate set or
hypothesis changed.

## Limits

Constructed benchmark family; operator-declared campaign (not a new search algorithm); overhead
includes solver time (the control plane's share is not isolated); one host; one salt; one SIGKILL,
not a soak; no external reviewer.

## Reproduce

```bash
python3 scripts/evolution_iocp/run3.py
python3 scripts/evolution_iocp/finalize3.py
python3 artifacts/iocp3/bundle/verify_iocp3_offline.py artifacts/iocp3/bundle
```
