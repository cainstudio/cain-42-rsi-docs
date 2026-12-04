# Memory and Continuity

Implementation: `memory.py` (E63–E65), `intent.py` (E64), `worker.py`/`longrun.py` (E65), `mission_graph.py`.
Tests: E63/E64/E65 memory and recovery suites.

## Preserved

- 12 layers: working, episodic, semantic, procedural, causal, identity/authority, mission, failure, evidence,
  strategic, delegation, verified skill.
- Encrypted content/provenance (AES-256-GCM, AAD tenant/id).
- Provenance: actor, mission, written-at, source refs.
- Chain per tenant/mission; contradictions flagged; quarantine; tombstones; export.
- Scored retrieval with an explanation of token overlap, truth weight, recency and class.
- Consolidation keeps source rows and `evidence_refs`.

## Continuity

- Journal and checkpoints survive process restart; resume verifies digest and contract identity.
- Execution intents + artifact reconciliation prevent re-running a completed step.
- Queue leases recover from worker crashes; `adopt` handles a database restart.
- Mission graph node status and invalidation are included in the v3 evidence bundle.

## Verified vs remembered

The intelligence snapshot separates OBSERVED, HYPOTHESIS and VERIFIED. A stored agent statement is `ASSERTED`
unless a deterministic verifier recorded a pass. Repetition does not upgrade truth.

## Not implemented

- Semantic retrieval/embeddings.
- Automatic retention purge, contradiction resolution, or cross-mission transfer.
- Encryption of the access log.
- Memory compaction under a token budget.
- Reconstruction accuracy measured against ground truth.
