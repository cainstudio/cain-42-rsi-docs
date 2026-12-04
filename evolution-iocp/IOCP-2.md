# IOCP-2 — operating the capability stack on a full held-out benchmark family

**Verdict: `OPERATIONAL_BENCHMARK_REPRODUCTION_VERIFIED`** · OMEGA-000000950 (ALLOWED)
**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL** · external review: NOT OBTAINED

## The question IOCP-1 left open

IOCP-1 showed that a sealed capability can be *dispatched* under governance and refused when
unauthorised, on 36 tasks. IOCP-2 asks the operational question that matters at scale:

> Can the governed path reproduce a **sealed benchmark result exactly**, on **every row** of a
> held-out family, with injected refusals, a fourth capability activated, and the run cost
> measured?

## What was built / changed

Only two code changes were needed, which is the point of the IOCP-1 architecture:

- `cain/control_plane/adapters.py` — one new adapter, `iop.parity_support`, wrapping IOP-1's
  (sealed 924) Walsh support recovery with exact support-mask scoring;
- `scripts/evolution_iocp/{run2,finalize2,publish2,pin_iocp2_block}.py` — the IOCP-2 campaign,
  bundle builder, publisher and pin.

The journal, permits, registry gate, dispatcher, KPI ledger and agenda engine were reused
**unchanged** from IOCP-1.

## What executed (one run)

| Measurement | Result |
|---|---|
| tasks through the production boundary | **2,058** (2,040 ACX `unseen_b` + 18 IOP parity) |
| parity with the offline reference | **2,058 / 2,058** |
| ACX `unseen_b` accuracy via governance | **0.880882** |
| ACX sealed `FULL` accuracy (seal 880) | **0.880882** |
| difference | **0** (exact) |
| injected expired permits | **15**; effects **0** |
| IOP-1 Walsh support recovery | **18/18** |
| journal | **2,074** signed chained entries |
| latency per governed dispatch | p50 **8.03 ms**, p95 **14.51 ms** |
| wall clock | **26.6 s** |
| model calls / money | **0 / $0** |

Hypotheses H1–H6 all **PASS** → `OPERATIONAL_BENCHMARK_REPRODUCTION_VERIFIED`.

## What this does and does not prove

- **Does:** the operational wrapper does not degrade a verified capability; the sealed result is
  reproducible through governance on a complete external-benchmark family; refusals stay at zero
  effects under load; the journal is durable across a reopen; coverage rose from 3 to 4.
- **Does not:** it is not an independent benchmark (the ACX split salt is public), it covers one
  of six ACX families, the parity comparison shares in-process code, and there is no external
  reviewer.

## D1 (disclosed)

The first IOCP-2 run injected a refusal by **skipping** the request, which removed those rows from
the scored set and produced 0.8806 against the sealed 0.8809. The injection now refuses with zero
effects and then **re-issues the same request** with a valid permit, so all 2,040 rows are scored
and the reproduction is exact. No threshold, task, salt or hypothesis changed.

## Reproduce

```bash
python3 scripts/evolution_iocp/run2.py        # 2,058 dispatches -> artifacts/iocp2/
python3 scripts/evolution_iocp/finalize2.py   # bundle + self-verify (26/26)
python3 artifacts/iocp2/bundle/verify_iocp2_offline.py artifacts/iocp2/bundle
```

Published: `/iocp2.html`, `/iocp2-snapshot.json` on cainstudio.online, mcpgate.online,
clawx.click and the Hugging Face Space; bundle
`clawx.click/evidence/iocp2-benchmark-reproduction-2026-11-29/`; claim `C-IOCP2`; homepage block
`#iocp2-front` directly under the AGI–RSI portal; the live portal's newest sealed record.

## Next

1. Reproduce the remaining five ACX families (the harness already generalises).
2. Activate the next deterministic engines (META policy, ORG-1 stack, IOP-2 learners).
3. Run the same harness on a labelled corpus outside this repository — the only way to turn
   "reproduction" into "independent evaluation".
