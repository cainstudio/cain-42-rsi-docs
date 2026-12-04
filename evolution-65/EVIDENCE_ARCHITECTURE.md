# Evidence Architecture

Implementation: `cain/aos/evidence65.py`, `scripts/evolution65/verify_e65_offline.py`.
Tests: `test_evidence_v2_*`.

## Bundle v2 contents

| File | Contents |
|---|---|
| `manifest.json` | schema, file digests, journal head, contract digest/version, determination, ClawX head |
| `mission.json` | contract, state, verified criteria, completion determination |
| `plans.json` | plan versions and contract amendment history |
| `decisions.jsonl` | every CAIN decision event |
| `checkpoints.jsonl` | checkpoint event count + current checkpoint |
| `memory.jsonl` | decrypted memory records with chain fields |
| `resources.json` | budget snapshot |
| `events.jsonl` | full mission journal (chained) |
| `results.json` | step results and effect digests (when supplied) |
| `clawx.jsonl` | classified event stream (its own chain, when supplied) |
| `artifacts/` | artifact bytes |
| `verify_e65_offline.py` | standalone verifier |

## Completion determination

| State | Determination |
|---|---|
| COMPLETED with every criterion passed + evidence | `COMPLETED` |
| COMPLETED without that | `INCONSISTENT_COMPLETION` → verifier fails |
| PARTIALLY_COMPLETED, DENIED, CANCELLED, FAILED, EXPIRED, QUARANTINED, VERIFICATION_FAILED | the state itself |
| anything else | `IN_PROGRESS` |

A completed mission is therefore distinguishable from a partial, denied, cancelled or failed one by a
machine-readable field, and a forged "completed" without evidence fails.

## Verifier checks

1. every file digest;
2. journal `seq`/`prev_hash`/digest/head;
3. memory chain;
4. ClawX chain and class validity;
5. contract digest recomputed and matched to the pin;
6. completion determination consistency;
7. plan version continuity and digests;
8. every `EXECUTED` step has an `ALLOW` decision;
9. artifact digests match the effect records;
10. denied/skipped steps produced no artifact.

Exit 0 only when all pass; otherwise a typed problem list.

## What it does not prove

- That the engine's verdict is correct.
- That the host was not compromised before export.
- That the manifest itself was not rewritten (this is why the anchor exists).
- That a memory record is true.

## Trust model

A signature proves a key signed a record. A chain proves ordering relative to a pinned head. An artifact digest
proves the bytes at export. None of these prove truth or independent audit. See `EVIDENCE_TRUST.md` in E64 and
`THREAT_MODEL.md` here.

## Reproduce

```bash
python3 -m pytest tests/test_e65_aos.py -k evidence -q
python3 scripts/evolution65/verify_e65_offline.py artifacts/e65/missions/<run>/<kind>/evidence
```
