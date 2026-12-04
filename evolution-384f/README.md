# Evolution 384-F — Durable Federated Governed Memory

**Status: AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL.** A capability study for the owner’s shared-memory
pillar: the federated boundary must survive restart.

## Question

E382-F proved the cross-domain boundary in memory; E383-M made a single domain durable. After a process
restart, do the records, the scoped grant, the revocation and the nonce replay protection still hold?

## Design

- Two domains A/B; A writes 10 signed hash-chained records, B writes 6.
- SQLite WAL `synchronous=FULL`; 3 restarts; a scoped A→B grant; revocation + restart; a replayed nonce;
  forged/expired/wrong-grantee grants; cross-domain write; direct tamper.
- Two salts; 0 model calls.

## Result — `DURABLE_FEDERATED_MEMORY_SUPPORTED`

| check | result |
|---|---|
| records after 3 restarts | **16 each** (16,16,16,16), both chains valid |
| scoped grant persists | **10/10** A records still visible to B |
| revocation persists | **0** after revoke + restart |
| replayed nonce | refused (`NONCE_REPLAY`) |
| cross-domain write | refused (`CROSS_DOMAIN_WRITE`) |
| forged / expired / wrong-grantee | **0 each** |
| direct tamper | detected; restore clean |
| every hit | `grants_authority:false`, `executable:false` |

**The finding:** the federated boundary survives restart. Records, grants, revocation and replay
protection are durable; memory never authorizes.

## Evidence

- Bundle: https://clawx.click/evidence/e384f-durable-federated-memory-2026-11-26/
- Page: https://cainstudio.online/e384f.html
- **OMEGA-000000442 ALLOWED** · Merkle `73e4909c…` · verifier **29/29** · tamper **14/14**.
- Tests `tests/test_e384f.py` (7 pass).

## Limits

Constructed agents and records on one host; SQLite WAL `synchronous=FULL`; a grant is a read scope, not
a trust transfer; tamper is detected on read, not prevented; two domains in one store, not a distributed
multi-host guarantee; 0 model calls; engine source withheld; external reviewer **NOT OBTAINED**.

## Namespace (D0)

First written as E384-M; a concurrent session claimed E384-M (“effect–intent reconciliation”) and
overwrote the namespace while the first launch was importing. E384-F was re-created with fresh salts;
E384-M and its artifacts are untouched.
