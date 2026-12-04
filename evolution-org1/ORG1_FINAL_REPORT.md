# ORG-1 — the cognitive organism

**Status: AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · external review: NOT OBTAINED**
**Seal: OMEGA-000000930 ALLOWED · bundle `org1-cognitive-organism-2026-11-29`**

## What was already true before this mission

- CAIN-42 had a large body of governance, memory, collective, RSI and capability
  work. The **CII** audit recorded `VERIFIED: 0` for inherited capabilities: the
  missing piece was a capability that a later generation actually inherits and
  reuses.
- ACX (seal 880) had a **verified** surface-invariant causal-reading capability
  and a measured weakness: its fixed solver scored **0.897** on original CLADDER
  text but **0.588** on a meaning-preserving paraphrase. That is a real,
  measured, 30-point surface gap — the starting point for ORG-1.
- The repository already contained several five-generation inheritance organisms
  (notably IOP-1 and the CIC line). ORG-1 makes **no novelty claim** over them.

## What was built

`cain/organism/` — one executable loop, not a dashboard:

| stage | module | behaviour |
|---|---|---|
| observe | `domain.py` | measures per-family accuracy on real CLADDER stories |
| discover | `cycle.py` | selects the **measured** worst surface family and its candidate pool |
| experiment | `cycle.py` | evaluates competing mechanisms at equal row budget |
| verify | `cycle.py` | story-disjoint verification split; McNemar; no-regression gate |
| inherit | `registry.py` | Ed25519 + SHA-256 chained SQLite registry; refuses `VERIFIED` without passing gates |
| compose | `cycle.py` | inherited stack vs each component on the joint family set |
| transfer | `cycle.py` | unseen mixed notation under two committed holdout salts |
| improve the improver | `cycle.py` | fixed grammar order vs value-of-information policy; then a gate-aware v2 |
| activate | `activation.py` | production MCPGate interceptor + single-use JIT capability |
| evidence | `evidence.py`, `verify_org1_offline.py` | signed manifest, Merkle root, standalone verifier |

## Measured result

Two capability generations admitted by pre-registered gates:

| generation | gap (measured) | capability | dev gain | verify gain | McNemar p |
|---|---|---|---|---|---|
| G1 | `spelled` | `spelled_pct` | +0.282 | +0.189 | 6.1e-6 |
| G2 | `pct_word` | `unit_canon` | +0.296 | +0.189 | 1.2e-5 |

- **Inheritance works.** G2 began from G1's mechanisms; the registry records
  parents, gates and the justifying evidence. A restart reproduces the same
  mechanisms, the same accuracy and a valid chain.
- **The capability generalised beyond its selection family.** `unit_canon` was
  selected on `pct_word` and also closed `per_cent` and `out_of_100`; a third
  generation found no remaining dev gap below 0.85 and **stopped honestly**.
- **Composition** on the joint set (`per_cent`, `out_of_100`, `spelled`, verify):
  seed 0.591, unit 0.730, spelled 0.654, **inherited 0.793** — beats the best
  component by 6.3pp (pre-registered bar: 2pp). SUPPORTED.
- **Transfer** to an unseen mixed notation (two committed holdout salts):
  **0.638 → 0.894** (+25.6pp) and **0.600 → 0.869** (+26.9pp). SUPPORTED.
- **RSI-1**: holdout mean rose **0.665 → 0.706 → 0.826 → 0.826** (primary) and
  **0.656 → 0.699 → 0.839 → 0.839** (replication). SUPPORTED.
- **RSI-2**: on a fresh notation, the value-of-information policy found the same
  verified capability in **1** candidate measurement vs **6** for the fixed
  grammar order. SUPPORTED (5 measurements saved = 5×220 rows).
- **RSI-3**: the gate-aware v2 policy **tied** v1 (1 vs 1 measurement) on a
  further fresh notation. **NOT_SUPPORTED**. This is the honest plateau: one
  improved process, no evidence of compounding meta-improvement.
- **Governed activation**: 40 unseen tasks, **0.900** through MCPGate with
  single-use JIT, identical to the offline pipeline; unlisted tool, replay,
  revocation and permit-budget controls all refused.
- **Adversarial**: label shuffle 0.894 → 0.519 (no label leak); pure unary
  capability with no data/solver import; both salts same direction.

## Acceptance gates

A PASS · B PASS · C PASS · D PASS · E PASS · F PASS · G PASS · H PASS · I PASS ·
J PASS · **K NOT_SUPPORTED (plateau, published)** · L PASS · **M NOT_TESTED
(single-lineage campaign)** · N PASS · O PASS · P PASS.

## Honest limitations

- Surface normalisation on one benchmark family. Not general intelligence, not AGI.
- The **candidate grammar is operator-declared**; the organism selects, verifies,
  composes and transfers, it does not write arbitrary new code.
- Surfaces are constructed, semantically preserving perturbations of real stories.
- RSI-3 is a **single-step** policy change on one fresh family, not longitudinal
  compounding. It is published as a negative.
- The verifier is **record-level**: it re-executes the capability transformations
  and recomputes every aggregate and hypothesis, but does not re-run E161.
- No external reviewer, no independent replication, no third-party audit.
- No model calls, no weights changed, no money spent.

## Seal history (do not cite stale seals)

- **927 DENIED** and **928 DENIED** were **packaging failures** (the manifest was
  signed before a late snapshot edit, then a placeholder `MERKLE_ROOT.txt` was
  hashed). No measurement changed. **930 ALLOWED** is the current seal after the
  circularity was removed.

## Evidence

- Bundle: https://clawx.click/evidence/org1-cognitive-organism-2026-11-29/
- Verifier: `python3 -I verify_org1_offline.py` → **19/19**
- Page: https://cainstudio.online/org1.html (also mcpgate.online, clawx.click)
- Snapshot: `/org1-snapshot.json`
- Claim: `C-ORG1`
- Run: `python3 -m cain.organism.run` (≈75 s, 0 model calls)
- Tamper: 5/5 rejected (Merkle root, file hash, verdict, registry state, capability probe)

## Next most important bottleneck

The evidence endpoint is now the limit, not the promotion rule. ORG-1 can discover
and inherit surface capabilities, but the two RSI levels above first-order both
reduce to **policy comparisons on one constructed family**. The next experiment
must (a) run the loop across **at least two independent capability domains**, and
(b) test a **second meta-generation** with fresh seeds before any RSI-3 claim can
be considered.
