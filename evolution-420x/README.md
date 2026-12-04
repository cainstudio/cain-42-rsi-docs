# E420-X — Cross-mission governed memory with an earned-attestation firewall

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

## Question

Three missions share components. Can one governed memory let each mission solve a task whose
missing component was earned by a **different** mission, and can an earned-attestation firewall admit
every genuine macro while refusing fabricated credentials?

## Design (constructed microcosm, 0 model calls)

- Unary functions over Z/1009; six primitives; 18 distinct two-primitive components.
- M1 owns components 0–5, M2 6–11, M3 12–17. M1 depends on M2, M2 on M3, M3 on M1.
- Agents: `alpha` (M1), `beta` (M2), `gamma` (M3), `delta`/`epsilon` (independent attesters),
  `mallory` (insider). Search runs in real OS processes.
- G1: six components per mission. G2: eight `own ∘ foreign` tasks per mission. G3: four
  `stored compound ∘ second foreign` tasks per mission.
- Sealed: two committed salts, 36 tasks per salt, 24 secret inputs per task.
- Arms: `ISOLATED`, `SHARED`, `FIREWALLED`, `FIREWALLED_POISON`.
- Firewall: a foreign macro is usable only with ≥2 distinct non-owner signed correctness
  attestations **and** ≥2 distinct mission-use signers.
- Poison: wrong-behaviour macro, fabricated attestation list, decoy, fabricated promotion.

## Result

| arm | salt 1 | salt 2 |
|---|---|---|
| SHARED | 36/36 | 36/36 |
| FIREWALLED | 36/36 | 36/36 |
| FIREWALLED_POISON | 36/36 | 36/36 |
| ISOLATED | 4/36 | 5/36 |

Firewall: 3/3 fabricated or unattested credentials refused, 1/1 wrong-behaviour macro refused,
promotion refused, library clean, 0 false refusals. Memory: chain and signatures valid, direct
tamper detected, cross-tenant read/write refused, 3/3 memory-only authority attempts refused.

**Verdict: `CROSS_MISSION_ATTESTATION_FIREWALL_SUPPORTED`.**

## Files

- Engine (withheld from the public bundle): `cain/cain2027/e420x/{run,domain,memory}.py`
- Auditor: `cain/cain2027/e420x/verify_e420x_offline.py`
- Pipeline: `scripts/evolution420x/*.py`
- Evidence: `artifacts/e420x/` and `artifacts/e420x/bundle/`
- Public: `/e420x.html`, `/e420x-snapshot.json`, `/e420x-tamper.json`
- Seal: OMEGA-000000576 (ALLOWED)

## Reproduce

```bash
python3 -m scripts.evolution420x.freeze_e420x
python3 -m cain.cain2027.e420x.run
python3 scripts/evolution420x/finalize_e420x.py
python3 scripts/evolution420x/tamper_e420x.py
python3 scripts/omega_seal/seal_publications.py --only e420x-cross-mission-memory-2026-11-27
python3 scripts/evolution420x/publish_e420x.py
python3 -I artifacts/e420x/bundle/verify_e420x_offline.py artifacts/e420x/bundle
```

## Limits

A constructed microcosm; deterministic OS-process agents, not LLM agents; the generation-2 tasks are
built to need an own and a foreign component, so the isolated gap is structural; attestations verify
behaviour on an attester's own six inputs, not mission usefulness; the insider is a declared, weak
adversary; one host; external reviewer NOT OBTAINED; no third-party audit; not general RSI.
