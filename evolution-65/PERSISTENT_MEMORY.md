# Persistent Memory

Implementation: `cain/aos/memory.py` (E63/E64) + E65 additions. Tests: E63/E64 memory tests,
`test_memory_layers_relevance_and_consolidation_keep_evidence`, lab E65-29..31.

## Twelve layers

WORKING, EPISODIC, SEMANTIC, PROCEDURAL, CAUSAL, IDENTITY_AUTHORITY, MISSION, FAILURE, EVIDENCE (E63) plus
STRATEGIC, DELEGATION, VERIFIED_SKILL (E65). One SQLite table, one access path, one chain per tenant/mission.

## Properties

| Property | Implementation | Limit |
|---|---|---|
| Encrypted at rest | AES-256-GCM content + provenance, AAD tenant/id | keyring compromise |
| Provenance | actor, mission, written_at, source refs | caller-supplied actor string |
| Versioning | `version` + `supersedes` | no automatic merge |
| Retrieval | exact key, substring, scored lexical | no embeddings |
| Relevance | `search_scored` with score components | bag-of-words |
| Contradiction | distinct content digests per key | lexical only |
| Correction | new record with supersedes; originals kept | no in-place edit |
| Expiration | `valid_until` filtered on query | no purge scheduler |
| Retention | `retention_days` stored | not enforced |
| Tenant isolation | tenant filter + AAD | direct SQL with key |
| Integrity | SHA-256 chain per mission | UPDATE not trigger-blocked |
| Backup | E64 verified backup/restore | local |
| Retrieval audit | `access_log` | no export of the log yet |
| Poisoning | regex quarantine + named release | paraphrases bypass |

## Retrieval explanation

`search_scored(text)` returns, per hit:

```
score = 0.55*token_overlap + 0.20*truth_weight + 0.15*recency + 0.10*class_weight
why   = {token_overlap, truth, recency, class}
```

The record itself carries provenance and a digest, so an important conclusion can be traced to the source rows.
This is an explanation of **selection**, not a proof that the content is true.

## Consolidation

`consolidate(mission_id, key, evidence_refs=[...])`:

1. reads source rows (preserved);
2. merges content naively;
3. writes a `DERIVED` summary with `consolidated_from`, omission count and `evidence_refs`;
4. records the consolidation row with source ids;
5. never deletes the sources.

A summary can therefore be checked against the originals and against the evidence it cites. The summary cannot
authorize anything (`grants_authority: false`).

## What is not implemented

- Semantic retrieval, embeddings, reranking.
- Automatic memory expiration.
- Automatic contradiction resolution (flags only).
- Cross-mission memory transfer with consent (policy field exists; no workflow).
- Memory loss/reconstruction benchmarks against ground truth.
- Encryption of the access log.

## Honest sentence

> CAIN preserves selected, governed, provenance-bearing memory across sessions. It does not remember everything,
> and it never treats a memory record as authority.
