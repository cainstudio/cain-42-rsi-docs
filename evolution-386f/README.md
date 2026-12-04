# Evolution 386-F — Cross-Domain Conflict and Audit

**Status: AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL.** A capability study for the shared-memory pillar:
when two trust domains disagree about the same fact, show both and audit the conflict first.

## Question

Two domains write signed claims about the same 10 facts; on 3 they disagree. Does the governed memory
silently overwrite one domain, or show both and spend a fixed audit budget on the contested facts?

## Design

- Domains A and B; 10 facts; 3 conflicts (facts 0, 1, 2); 7 agree; 20 signed hash-chained claims.
- Budget 3 audits: `BLIND_MERGE` (latest-wins), `SHOW_BOTH`, `AUDIT_CONFLICT` (contested first),
  `AUDIT_RANDOM` (3 facts by a committed draw).
- 2 salts; 0 model calls.

## Result — `CROSS_DOMAIN_CONFLICT_AUDITED`

| check | result |
|---|---|
| claims visible | **20/20** |
| conflicts marked | **3/3** (facts 0,1,2) |
| conflict-first audit | **3/3** resolved |
| latest-wins merge | hides **3/3** |
| random budget-3 audit | drew [0,6,8] and missed |
| chains | valid for both domains |

**The finding:** both claims stay visible; the conflict is evidence, not a winner. A latest-wins merge
silently drops one domain; a full view marks the conflicts; a budget spent on the contested facts
resolves them, while a random budget can miss. Memory never chooses a side and never authorizes.

## Evidence

- Bundle: https://clawx.click/evidence/e386f-cross-domain-conflict-2026-11-26/
- Page: https://cainstudio.online/e386f.html
- **OMEGA-000000448 ALLOWED** · Merkle `dba3578a…` · verifier **28/28** · tamper **13/13**.
- Tests `tests/test_e386f.py` (7 pass).

## Limits

Constructed facts and agents on one host; the audit is a truthful reference, not a deployment oracle;
the blind merge is a latest-wins policy; no external reviewer; 0 model calls; engine source withheld;
external reviewer **NOT OBTAINED**.
