# E454-N — One receipt from the colony's vote to the action

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

E452-N sealed the colony's vote; E446-N sealed the action. E454-N binds them into **one signed
receipt**: who voted, what they voted, what the colony decided, and the exact live decision/seal it
produced.

| check | result |
|---|---|
| live bindings verified | **8/8** |
| seal from another decision | 8/8 rejected |
| accept without an action | 8/8 rejected |
| reject with an action | 8/8 rejected |
| flipped vote | 8/8 rejected |
| replay against another record | 8/8 rejected |
| bound seals `authorizes=false` | **8/8** |

A decision receipt must bind the action it produced; otherwise a colony can vote one thing and act
another.

Verdict: **VOTE_ACTION_BINDING_SUPPORTED** (H1–H4; H5 external review blocked).
Evidence: https://clawx.click/evidence/e454n-vote-action-binding-2026-11-27/ (OMEGA-000000705).
