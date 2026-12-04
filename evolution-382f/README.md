# Evolution 382-F — Federated Governed Memory across Trust Domains

**Status: AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL.** A capability study for the owner’s shared-memory
pillar: one governed memory inside a trust domain, an explicit signed read scope across domains.

## Question

E380-M/E381-M measured one domain and cross-mission handoff. Can a foreign trust domain read a scoped
subset only through an explicit, signed, revocable grant — with no cross-domain write and no authority
from memory?

## Design

- Two domains, A and B; two agents each (A1/A2, B1/B2).
- A writes 30 signed, hash-chained records (3 kinds × 2 agents × 5); B writes 19 (incl. an m2 record).
- A→B grant: kinds `action`+`result`, mission `m1`, signed by A’s root, expiry.
- Checks: intra-domain visibility; default deny; scoped exposure; revocation; forged/expired/
  wrong-grantee grants; cross-domain write; no authority; chain/tamper.
- Two salts; 0 model calls.

## Result — `FEDERATED_GOVERNED_MEMORY_SUPPORTED`

| check | result |
|---|---|
| A reads its own domain | 30/30 |
| B reads its own domain | 19/19 |
| B reads A without a grant | 0 |
| scoped A→B grant | 20/30, exactly action/result in m1 |
| after revocation | 0 |
| forged / expired / wrong-grantee | 0 each |
| cross-domain write | refused (`CROSS_DOMAIN_WRITE`) |
| memory-only authority | refused; every hit `grants_authority:false` |
| chains + tamper | valid; a direct flip detected; restore clean |

**The finding:** cross-domain memory is a **signed read scope, not a trust transfer**. A foreign agent
sees exactly the grant’s kinds and mission, loses access on revocation, cannot write into the source
domain, and every hit remains evidence.

## Evidence

- Bundle: https://clawx.click/evidence/e382f-federated-memory-2026-11-26/
- Page: https://cainstudio.online/e382f.html
- **OMEGA-000000436 ALLOWED** · Merkle `f6ab17da…` · verifier **27/27** · tamper **13/13**.
- Tests `tests/test_e382f.py` (7 pass).

## Limits

Constructed agents and records on one host; one SQLite database per run; signatures/chains detect
tampering on read, not prevent a file write; a grant is a read scope, not a trust transfer; two domains
in one store, not a distributed multi-host guarantee; 0 model calls; engine source withheld; external
reviewer **NOT OBTAINED**.

## Namespace (D0)

The design was first written as E382-M; a concurrent session claimed E382-M (“a valid signature is not a
true record”) and overwrote the namespace while the first launch was importing. E382-F was re-created
with fresh salts in a dedicated namespace; E382-M and its artifacts are untouched. This is a collision,
not a result.
