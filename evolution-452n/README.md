# E452-N — A multi-agent decision needs its own receipt

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

E446-N seals the individual decision; E450-N shows that agents sharing a memory can agree on the
same wrong thing. This study seals the **colony's vote**: 8 records, 3 agents, each signing its vote
over canonical JSON; the verifier recomputes the outcome and binds the record.

| check | result |
|---|---|
| unsigned receipts accepted | **0/8** |
| signed receipts verified | **8/8** (8/8 replication) |
| forged signature rejected | 8/8 |
| flipped vote rejected | 8/8 |
| changed outcome rejected | 8/8 |
| replay against another record rejected | 8/8 |
| duplicate voter rejected | 8/8 |

The receipt binds the record, voters, votes and outcome — not the truth of the agents' reasons.

Verdict: **COLONY_VOTE_RECEIPT_SUPPORTED** (H1–H5; H6 external review blocked).
Evidence: https://clawx.click/evidence/e452n-colony-vote-receipt-2026-11-27/ (OMEGA-000000687).
