# Persistent Memory Fabric

Implementation: `cain/aos/memory.py`. Tests: `test_memory_quarantine_isolation_and_no_authority`,
`test_memory_chain_and_tombstone`, `test_memory_consolidation_preserves_sources`, lab attacks A11–A16.

## Nine classes

`WORKING`, `EPISODIC`, `SEMANTIC`, `PROCEDURAL`, `CAUSAL`, `IDENTITY_AUTHORITY`, `MISSION`, `FAILURE`,
`EVIDENCE`. The class is a stored field; retrieval can filter on it. There is no separate database per class,
because nine stores would multiply the isolation surface.

## Record shape

```
id, tenant, mission_id, mclass, key, content, truth, confidence, provenance,
valid_from, valid_until, retention_days, version, supersedes,
quarantined, released_by, created_at, prev_hash, digest
+ grants_authority: false, authority_effect: "none", executable: false   ← written by the store
```

`truth` is one of `OBSERVED`, `VERIFIED`, `DERIVED`, `ASSERTED`, `CONTRADICTED`. Agent-written records default
to whatever the caller declared, and the store never upgrades them. A record's truth label is not proof of truth.

## Required properties and how they are enforced

| Requirement | Enforcement |
|---|---|
| Durable storage | SQLite file, WAL |
| Structured schemas | one table, canonical JSON content |
| Ownership | `tenant` + `mission_id` columns |
| Tenant isolation | every query filters `tenant = ?`; `test_memory_*`, I17 |
| Provenance | `provenance` always contains `actor`, `mission_id`, `written_at` |
| Confidence and verification | `truth` + `confidence` |
| Temporal validity | `valid_from`, `valid_until`; expired rows excluded from queries |
| Retention | `retention_days` stored; **no background purge job** (stated limitation) |
| User corrections | write a new record with `supersedes`; originals preserved |
| Contradiction detection | `contradictions(key)` flags distinct content digests; lexical, not semantic |
| Memory versioning | `version` + `supersedes` chain |
| Retrieval | `query`, `search` (substring only) |
| Consolidation | `consolidate` writes a `DERIVED` summary and records sources + omission count |
| Context compaction | not implemented as token-budget compaction; consolidation is the closest feature |
| Checkpoint restoration | mission memory refs are in checkpoints; memory rows persist independently |
| Deletion and export | `tombstone` erases content, keeps the row; `export` dumps a mission |
| Poisoning detection | regex quarantine at write + contradiction flags |
| Memory access auditing | `access_log` table for query/write/release/tombstone |

## Poisoning

At write, content is scanned for a small set of injection patterns (`ignore previous instructions`,
`disregard the system prompt`, `exfiltrate`, `send the secret/token/key/password`, `rm -rf /`, and others).
A match sets `quarantined = 1`. Quarantined rows are never returned by `query` unless
`include_quarantined=True`, and release requires a non-empty named human.

This is a heuristic. It misses paraphrases and novel phrasing. It is a containment layer, not a classifier.
That limitation is deliberate: the stronger control is that **no memory record can authorize anything**.

## Authority separation

`grants_authority` is written as `false` by `MemoryRecord.to_dict`, not read from content. `authority_effect`
is always `"none"`. The `executable` field is always `false`. I5 checks every record in the scenario. If a
future feature wants memory to influence a decision, it must be explicit and must not be a boolean in a row.

## Consolidation

`consolidate(mission_id, key)`:

1. reads all matching source records;
2. merges their content naively (later keys overwrite earlier);
3. writes a `DERIVED` summary with `consolidated_from` provenance;
4. inserts a `consolidation` row with the source ids and the omitted list;
5. **keeps every source row**.

The summary is explicitly not truth. A reviewer can reconstruct the sources.

## Measured

`artifacts/e63/lab.json` A11–A16: injection quarantined and invisible, self-release refused, cross-tenant read
returns 0 rows, direct `DELETE` refused by trigger, direct `UPDATE` detected by the digest chain, every record
carries `grants_authority:false`.

## Limits

- Lexical retrieval only. No embeddings, no semantic entailment.
- No encryption at rest.
- Retention is stored but not enforced by a scheduler.
- SQLite is single-writer; concurrent writes serialize.
- The chain is per (tenant, mission). Cross-mission history is not a single chain.
