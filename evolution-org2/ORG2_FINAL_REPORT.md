# ORG-2 — cross-domain replication

**Status: AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · external review: NOT OBTAINED**
**Seal: OMEGA-000000936 ALLOWED · bundle `org2-quantitative-organism-2026-11-29` · commit recorded in the report**

## Why this exists

ORG-1 (seal 930) proved the cycle on **one** capability family (numeric surface
normalisation over real CLADDER stories) and explicitly named its own bottleneck:
a single constructed family. ORG-2 tests whether the **same mechanism** replicates
in a genuinely different cognitive domain, and whether a **new campaign** can
inherit a **previous campaign's** capabilities.

## Domain

Quantitative **unit conversion**. The base converter knows SI length/mass prefixes
and seconds/milliseconds only. It cannot convert miles, pounds, minutes or days.
Tasks: "Convert 3.5 miles to metres", exact numeric answer.

## Result

| step | measurement |
|---|---|
| cross-campaign import | **4** ORG-1 capabilities imported into a fresh registry |
| G1 `imperial_length` | 0 → 1.000 dev and verify (p ≈ 7e-43) |
| G2 `imperial_mass` | 0 → 1.000 dev and verify |
| G3 `time_big` | 0 → 1.000 dev and verify |
| composition | 0.333 each single family → **1.000** inherited |
| transfer, unseen target units | **0 → 1.000** on both salts (+100pp) |
| RSI-1 | **0 → 0.363 → 0.690 → 1.000** (both salts) |
| RSI-2 | **NOT_SUPPORTED** — VOI took 2 measurements, fixed order took 1 |
| RSI-3 | **NOT_TESTABLE** — only one family remains unsolved after inheritance, and it is the policy-selection family |
| compound units | still unsolved (0.100 / 0.079): declared out of scope |
| adversarial | label shuffle 1.000 → 0.000 |

## Acceptance gates

A PASS · B PASS · C PASS · D PASS · E PASS · F PASS (cross-campaign) · G PASS ·
H PASS · I PASS · **J NOT_SUPPORTED** · **K NOT_TESTABLE** · L PASS ·
**M NOT_TESTED** (single lineage) · **N NOT_TESTED** (numbers, not text; governance
is covered by ORG-1) · O PASS · P PASS.

## Honest findings

- The inheritance **mechanism replicates across domains** and across campaigns.
- The **value-of-information policy did not generalise**: in this domain its
  trigger heuristic prefers a narrower lexicon and costs an extra measurement.
  This is a real negative, not a bug.
- **RSI-3 cannot be tested in this domain** after inheritance: there is exactly
  one unsolved family and it is the one used to select the policy. Manufacturing
  a second family to "test" it would be dishonest, so the verdict is
  `NOT_TESTABLE` with the reason recorded.
- Compound units ("5 feet 3 inches") remain unsolved; they are the declared
  residual and the reason the domain has any headroom left.

## Seal history (do not cite stale seals)

**OMEGA-000000934 DENIED** was a **tooling failure**: the shared IP-guard G2 scan
exceeded the seal's timeout while the repo's evidence tree was large. A clean
re-run of G2 completed in 116 s with `CLEAN`; the bundle was re-sealed as
**936 ALLOWED**. No measurement changed.

## Related work

**IOP-2** (seal 931) independently reports the same meta-generation plateau.
ORG-2 claims no novelty over it. ORG-1 and ORG-2 together provide: a primary
domain with a real benchmark gap, a second domain with exact arithmetic, and
the same negative at the meta level.

## Verify

- https://clawx.click/evidence/org2-quantitative-organism-2026-11-29/
- `python3 -I verify_org2_offline.py` → **17/17** (re-executes every conversion)
- Page: https://cainstudio.online/org2.html (also mcpgate.online, clawx.click)
- Tests: `tests/test_org2.py` (8 pass)
