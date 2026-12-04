# Evolution 63 — CAIN AOS (Governed Autonomous Intelligence Operating Fabric)

**Status:** reference implementation, locally exercised. Not a production deployment.
**Starting commit:** `ea8a25603756ba9a88a2953fbdcc76ffe07cac76` (Evolution 62 committed on branch `evolution-47-48-49`).
**Package:** `cain/aos/` · **CLI:** `python3 -m cain.aos.cli` · **Docs:** this directory.

CAIN AOS is a governed mission runtime over the existing CAIN-42 primitives. It is **not** a new moat,
not an operating-system kernel, and not an AGI claim. It composes:

- the Agentic 75 engines (`cain_a75_engines/`) as capabilities;
- the E60 causal authority and E61 identity records, where a contract is bound to an agent;
- the E62 enforcement boundary (`cain/enforcement_fabric/`) for consequential operations;
- a durable mission journal, checkpoints, memory, budgets, delegation, recovery and verified skills.

## The one-line architecture

```
UNDERSTAND → PLAN → EQUIP → REMEMBER → EXECUTE → OBSERVE → LEARN → REPLAN → VERIFY → CONTINUE → COMPLETE
```

Every transition is journaled. Completion requires evidence, not a claim.

## Measured results (2026-11-13, this host)

| Check | Command | Result |
|---|---|---|
| E63 tests | `python3 -m pytest tests/test_e63_aos.py -q` | **27 passed** |
| E62 regression | `python3 -m pytest tests/test_e62_boundary.py tests/test_e62_bypass_lab.py -q` | **47 passed** |
| Capability inventory | `python3 -m cain.aos.cli catalog --json` | **75/75 catalogued, 74/75 executable through an adapter** |
| Adversarial lab | `python3 -m cain.aos.cli lab` | **34 attacks, 34 blocked, 0 bypassed** |
| Invariants | `python3 -m cain.aos.cli invariants` | **22/22 held; Z3 unsat for I3, I5, I10** |
| Reference missions | `python3 -m cain.aos.cli missions` | **3/3 COMPLETED, 3/3 offline-verified** |
| Benchmark | `python3 -m cain.aos.cli bench` | AOS **4/4 verified**, baselines **0/4** |

Raw records: `artifacts/e63/{lab,benchmark,invariants,capabilities,reference_missions}.json`.

## Quickstart

```bash
python3 -m cain.aos.cli catalog              # what capabilities exist and whether they run
python3 -m cain.aos.cli missions --out /tmp/e63   # three reference missions + offline verification
python3 -m cain.aos.cli lab                  # 34 adversarial attacks, observing protected state
python3 -m cain.aos.cli invariants           # I1..I22
python3 -m cain.aos.cli verify /tmp/e63/software_engineering/evidence
```

## What is real

- Mission state machine with explicit edges; no `DENIED` state exists.
- Append-only SQLite journal with SHA-256 hash chain, per-row digest, pinned-head truncation detection.
- Durable checkpoints; a tampered checkpoint is refused on resume.
- Memory fabric with nine classes, tenant isolation, provenance, quarantine, tombstones, contradiction flags.
- Real invocation of 74 Agentic 75 engines through their own `review`/`attest` entrypoints.
- Observable durable effect: a JSON artifact in a workspace, hashed before and after execution.
- Offline verifier (`scripts/evolution63/verify_e63_offline.py`) that imports no CAIN code.
- A benchmark that implements its own baselines in the same file, so the comparison is inspectable.

## What is not

- No third-party audit, no SOC 2, no certification.
- No production deployment. All measurements are local and single-process.
- No model is in the control path; "multi-model intelligence" is an interface, not a measured capability.
- No physical actuation. Physical safety is documented as out of scope (`PHYSICAL_AND_HYBRID_AGENTS.md`).
- The journal is tamper-evident relative to a pinned head, not immutable.
- The 74 engines review **sample records**. An engine verdict is the engine's opinion about that record,
  not ground truth about a customer system.

## Honesty rules applied

- A denied operation is not counted as "no effect" unless the workspace was observed unchanged.
- A tool response is not success; `EXECUTED` is separate from `VERIFIED`.
- A memory record cannot grant authority (`grants_authority: false` is written by the store, not the caller).
- An LLM is never the authorizer. `MissionAuthority` is deterministic code.
- A capability appearing in the catalog does not make it available; the registry checks importability and the contract allowlist.

See `LIMITATIONS_AND_UNVERIFIED_CLAIMS.md` for the full list.
