# E95 — multi-agent research organization

## Implemented

Four distinct Ed25519 identities with fixed roles: proposer, verifier, reviewer, approver. The
authority object refuses duplicate identities and self-promotion. The registry requires the verifier
role to validate and the approver role to promote. The evidence records the signer of every promotion.

## What was measured

The experiment measures **organizational separation**, not a model-based collaboration gain. The
proposer generated the candidates; the verifier validated on the frozen split; the approver signed.
No candidate's author was its approver.

## What was not measured

There is no matched-budget comparison of single-agent vs identical-agent vs heterogeneous-agent
model collaboration in E95. The E93/E94 finding (no significant collaboration gain at equal budget)
stands. A claim that "multi-agent collaboration improves intelligence" is **not** supported here.

## Negative control

A candidate whose author was the approver was refused; a candidate promoted before validation was
refused. Both are recorded in `reward_hacking.json`.
