# E423-N — Who audits the failure?

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

E422-N showed a one-row re-audit defeats a false counterexample — assuming the auditor is honest.
E423-N makes the auditor Byzantine. Four agents share one signed, hash-chained memory; an insider
claims the truth is false; k auditors re-read the witness row, with colluders placed first.

| policy | colluding auditors tolerated | truth kept |
|---|---|---|
| trust any witness | 0 | 0% |
| one auditor | 0 | 0% under 1 colluder |
| two unanimous | 1 | 100% / 0% |
| majority of three | 1 | 100% / 0% (ties unanimous-2) |
| three unanimous | 2 | 100% |

Clean-world capability is 100% in every arm; the audit costs 1.43% of the isolated row reads.
Verdict: **NEGATIVE_KNOWLEDGE_AUDITOR_QUORUM_SUPPORTED** (H1–H6; H7 external review blocked).
A real two-process drill: one colluding auditor confirms, one honest auditor refutes, chain valid.

Evidence: https://clawx.click/evidence/e423n-auditor-quorum-2026-11-27/ (OMEGA-000000588 ALLOWED).
