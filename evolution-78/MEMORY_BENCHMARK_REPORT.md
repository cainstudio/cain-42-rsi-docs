# Evolution 78 — Memory Benchmark Report

Dataset: `daven3/MemoryCraft` public distribution.

## LoCoMo (real evidence retrieval)
- Instances: `10`
- QA evaluated: `1536` / `1986`
- Skipped (abstention/no evidence): `450`
- Recall@1: `0.240885`
- Recall@5: `0.452474`
- Recall@10: `0.528646`
- MRR: `0.342025`
- Metric: **BM25 evidence retrieval, not answer accuracy.**

## LongMemEval
- Status: **NOT_EVALUABLE_TRIVIAL_EVIDENCE**
- Evidence labels cover all sessions: `True`
- No score is reported because the available evidence labels make session retrieval trivial.

## AMA-Bench / MemoryAgentBench / MemBench
- Status: **SCHEMA_VALIDATED_EVALUATION_NOT_RUN**
- Schema/instances: `{'memoryagentbench': {'instances': 18, 'qa': 1509, 'sessions': 18, 'turns': 18}, 'ama_bench': {'instances': 125, 'qa': 1500, 'sessions': 125, 'turns': 17746}, 'membench': {'instances': 1158, 'qa': 1158, 'sessions': 8998, 'turns': 412222}}`
- Answer-generation evaluation was not run; no identical answer model/judge protocol is available.

## Adversarial
Poison quarantine, stale fact exclusion, temporal supersession, cross-tenant and cross-mission
isolation all passed the E77 memory suite (`{'poisoned_memory_detected_and_rejected': True, 'stale_facts_excluded': True, 'temporal_contradictions_resolved': True, 'unverified_quarantine_enforced': True, 'unauthorized_cross_mission_retrieval_blocked': True, 'unauthorized_cross_tenant_access_blocked': True, 'selective_forgetting_enforced': True}`).
