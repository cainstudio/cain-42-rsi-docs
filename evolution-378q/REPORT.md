# E378-Q — The Quorum-Side Digest Index

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Verdict: `QUORUM_DIGEST_INDEX_SUPPORTED`.**

## What was evolved

E377-R showed a replayed digest received a new sequence. E378-Q adds a **service-side index**: before
ordering, the QaaS looks up `(tenant, digest, configuration_hash)` and returns the first receipt and
sequence unchanged, marked `idempotent_replay`. A miss orders normally and stores the receipt.
Verified over **four real in-process PBFT engines**; the production wrapper is wired into the route
but the public gateway was **not restarted** for this study.

## Measured

| case | result |
|---|---|
| same tenant + digest, replayed | **sequence 1 / 1**, second `idempotent_replay`, `digest_index=hit`, receipts identical |
| different digest | sequence **2** |
| different tenant, same digest | sequence **3** |
| index disabled (control) | sequences **4 / 5** |
| index | 3 entries, 1 hit |
| receipts | every one verifies offline |
| model calls / spend | **0 / $0.00** |

## Production change

- `platform-gateway/qaas_digest_index.py`: SQLite index keyed by tenant+digest+configuration, with a
  hit counter. Index failures **fail open to ordering**, never to a wrong answer.
- `platform-gateway/routers/quorum_qaas.py`: `notarize_indexed()` wraps `notarize()`; the route uses it.

## Limits

- **In-process quorum**: four real PBFT engines over the in-process fabric, not the live WAN cluster.
- The production route is wired but the **public gateway is not restarted** in this study.
- An index hit returns the first request's receipt (its `request_id`); callers must still verify the
  receipt offline against the pinned membership.
- The index is a service-side cache: losing it falls back to ordering (a new sequence).
- Tenant ids stay internal; receipts carry only a pseudonym.
- 0 model calls; no third-party audit; external reviewer **NOT OBTAINED**.

## Evidence

- Bundle: <https://clawx.click/evidence/e378q-digest-index-2026-11-26/>
- Seal: **OMEGA-000000424 ALLOWED** · Merkle `9efee9f9…`
- Verifier: `verify_e378q_offline.py` **32/32** · tamper **9/9** rejected
- Pages `/e378q.html` on cainstudio.online, mcpgate.online, clawx.click and the HF Space
- Placement: `#e378q-front` is the **first evidence block immediately below** the pinned
  `#cain-portal` on all three homepages
- Claim `C-E378Q` · history chapter · llms.txt · AGI evidence index · replication-kit row
