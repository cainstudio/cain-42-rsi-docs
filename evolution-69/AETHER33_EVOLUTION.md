# AETHER-33 Evolutionary Memory

`CollectiveMemory` wraps the existing AETHER-33 engine and adds typed metadata: episodic, semantic, procedural,
causal, temporal. Every record stores tenant, field, provenance, confidence, valid-from, supersedes/superseded-by,
contradictions, source and status. Retrieval supports kind/field/as-of filters; superseded records are excluded unless
requested. Confidence decays with a 180-day half-life for reporting.

Preserved: injection quarantine, tenant isolation, `grants_authority:false`, no execution from memory.

## Synthetic MINTEval-inspired evaluation

20 update/interference cases plus contradiction and injection probes:

- update accuracy **1.0**
- temporal as-of accuracy **1.0**
- contradictions detected **1**
- injection quarantined **true**
- authority effect **none**

This is a small synthetic suite, **not** the 15.6k-pair MINTEval benchmark. Retrieval is lexical BM25, not semantic.
