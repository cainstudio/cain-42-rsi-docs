# CAP — the capability plane: activation, refusal, and a negative on the improver

**OMEGA-000000879 ALLOWED** · Merkle `e6a0ec08be215743e54d8328700cb75f099322ef92166668dd94a27e17339c07`
· 22/22 verifier · 7/7 tamper · 480 signed traces · 0 model calls · $0
· **AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

This closes the gap the CII audit named: the registry was evidence, not capability. Now the record
drives execution — and refuses what the record does not support.

## Verdict

```
CAPABILITY_ACTIVATION_VERIFIED_IMPROVER_NOT_SUPPORTED
```

| hypothesis | verdict | measurement |
|---|---|---|
| H1 activation | **SUPPORTED** | plane ≥0.90 on 4/5 tasks; 5/5 at 0.93–1.00; baseline 1/5 (mean gap ≈0.97) |
| H2 gate blocks | **SUPPORTED** | C12 downgraded to EXPERIMENTAL → **48/48 refusals, 0 executions**; ungated baseline 0/48 |
| H3 traces complete | **SUPPORTED** | **480** signed hash-chained invocations, chain verified, capability+function+reason+result on each |
| H4 persistence | **SUPPORTED** | fresh plane reloads the signed memory: **240/240** records recovered, replay **0.9271** on new worlds |
| H5 normalization | **SUPPORTED** | 3 legacy snapshots normalized from their own fields, **0 originals edited**; C02/C06/C07/C15 move off PROPOSED |
| H6 improver level-2 | **NOT_SUPPORTED** | M0 0.2041 → M1 0.2344 (**+0.0303** < 0.05) at equal total pulls |
| H7 improver level-3 | **NOT_SUPPORTED** | M1 0.2344 → M2 0.2344 (**0.0000** < 0.02) |

## What was actually built

1. **Legacy normalization** (`cain/capability_plane/normalize.py`) — derives a claim status from the
   snapshot's *own* declared fields (`overall` → `verdicts` → `five_verdicts` → `answer`), records the
   source field, never edits the original, and never upgrades a study's own PARTIAL. This is why
   mathematics and software engineering (E175) can enter the registry at all: their schema predated
   the normalized verdict.
2. **The plane** (`contracts.py`, `CapabilityPlane`) — loads the CII registry, gates selection on
   evidence state, refuses any requirement below VERIFIED, and invokes a spec-faithful contract:
   Wilson lower bound (C12), 2-of-3 quorum (C10), default-deny scope check (C14), cross-shard join
   (C08), value-of-information ordering (C15).
3. **Signed traces + governed memory** — every invocation writes a chained Ed25519 trace (capability,
   function, reason, input/output hashes, authorization) and an outcome record; a fresh plane reloads
   both and re-solves.
4. **Improver experiment** — 20-arm landscape, 240 pulls/campaign, 80 campaigns/seed, 6 seeds, 2 salts,
   equal total pulls. M0 fixed θ=0.5; M1 learns θ from 21 pilot campaigns; M2 re-learns from M1's.

## The two results that matter

**Activation is real and gated.** The ungated baseline fails all five tasks; the plane solves them
because it selects the capability the evidence admits. When C12 is downgraded to EXPERIMENTAL the plane
stops — 48 refusals, zero executions — while the naive executor keeps going and keeps violating scope.

**The improver does not pay for itself.** Learning the exploration policy from its own pilots gained
+0.0303 successes per campaign, below the pre-registered 0.05, because the 21 pilot campaigns are spent
from the same budget. Re-learning produced exactly zero further gain. This is the third independent
negative in the repo on "improve the improver" (E146, E147, and now CAP); it is published as such.

## Files

- `cain/capability_plane/` — `contracts.py`, `normalize.py`, `experiment.py`, `verify_cap_offline.py`
- `scripts/evolution_cap/` — `freeze_cap.py`, `run_cap.py`, `finalize_cap.py`, `tamper_cap.py`,
  `publish_cap.py`, `push_hf_cap.py`
- `tests/test_cap.py` — 4 tests (4 pass)
- `artifacts/cap/` — report, normalization, activation rows (720), 480 traces, 240 memory records,
  improver table, preregistration + freeze, limits, bundle

## Reproduction

```bash
python3 scripts/evolution_cap/freeze_cap.py     # already frozen
python3 scripts/evolution_cap/run_cap.py        # deterministic, ~13 s, no network
python3 scripts/evolution_cap/finalize_cap.py   # bundle + manifest + merkle + verifier
python3 scripts/evolution_cap/tamper_cap.py     # 7/7 rejected
python3 -I artifacts/cap/bundle/verify_cap_offline.py artifacts/cap/bundle   # 22/22
```

## Limits (also `CAP_LIMITATIONS.md`)

- The five contracts are **reference implementations of what sealed studies established**, not those
  engines. The claim is activation and gating, not re-measurement.
- Tasks are constructed microcosms over committed salts; passing them is not field evidence.
- The improver is a **policy-space** experiment on a designed landscape; even a positive would not be
  general RSI, and the observed result is negative.
- The NAIVE arm is deliberately ungoverned, so the gap measures what the gate prevents.
- Record-level verification; no external reviewer; `AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL`.

## Remaining blockers / next

1. **Durable state across process death** — the plane reloads memory inside one run; a true restart
   (kill the process, restart, resume) is not yet demonstrated.
2. **Composition** — the plane selects one capability per task; multi-capability workflows with
   dependency and interference checks are not built.
3. **A genuinely better improver** — three negatives suggest the bottleneck is the *signal*, not the
   policy space: an improver needs a low-variance estimate of its own improvement before it can pay for
   its pilots. That is the next experiment, not another hyperparameter sweep.
