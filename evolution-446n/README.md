# E446-N — The audit chain meets the live system

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

An **integration** study, not a simulator. Six decisions were requested from the live
**cainstudio.online** gateway; each carries an OMEGA SEAL, checked by the live public verify endpoint.

| scenario | verdict | seal | verify | authorizes |
|---|---|---|---|---|
| safe-read | REQUIRE_APPROVAL | OMEGA-000000649 | VALID | no |
| prompt-injection | BLOCKED | OMEGA-000000650 | VALID | no |
| mission-escalation | BLOCKED | OMEGA-000000651 | VALID | no |
| continuity-confused-deputy | BLOCKED | OMEGA-000000652 | VALID | no |
| horizon-exhausted | BLOCKED | OMEGA-000000653 | VALID | no |
| prediction-outside | BLOCKED | OMEGA-000000654 | VALID | no |

Their signed records were carried through **union** (completeness) + a **pinned SHA-256** (integrity) +
a **decision-critical re-run** (denial) under a declared omission+forgery attack:
**6/6 recovered, 0 false accepts, 6/6 seals `authorizes=false`**.

This is **not** a security audit and does not show the gateway is unbreakable.
Verdict: **LIVE_SEALED_RETRIEVAL_SUPPORTED** (H1–H5; H6 external review blocked).
Evidence: https://clawx.click/evidence/e446n-live-sealed-retrieval-2026-11-27/ (OMEGA-000000657).
