# CAIN AOS — Agent Operating Architecture

## Ten layers, one process

The specification asks for ten cooperating layers. They are implemented as modules in one Python package,
not ten microservices, because ten services would add failure modes without adding governance.

| Layer | Module | Contract |
|---|---|---|
| 1 Mission intelligence | `model.py` (`MissionContract`) | objective, principal, org, agent, criteria, constraints, risk |
| 2 Strategic planning | `composition.py` | dependency graph → topological order + estimate |
| 3 Capability acquisition | `capabilities.py` | manifest, eligibility, availability |
| 4 Persistent memory | `memory.py` | 9 classes, provenance, quarantine, chain |
| 5 Multi-agent coordination | `swarm.py` | bounded delegation, attenuation, result acceptance |
| 6 Execution runtime | `runtime.py` | authorize → execute → observe effect → journal → checkpoint |
| 7 Adaptive recovery | `recovery.py`, `supervisor.py` | classify, bound retries, detect no-progress |
| 8 Continuous governance | `governance.py`, `kernel.py` | typed decisions, state machine, approvals |
| 9 Verification and evidence | `verify.py`, `scripts/evolution63/verify_e63_offline.py` | bundle + import-free verifier |
| 10 Mission continuity | `journal.py` | hash-chained events, checkpoints, resume |

## Data flow

```
MissionContract ──create──▶ MissionControlKernel ──journal──▶ MissionJournal (SQLite, chained)
        │                          │
        │                          ├── checkpoint() ──▶ checkpoints table
        │                          └── assert_executable() ──▶ cancel/approval/expiry gate
        ▼
CompositionEngine ──plan──▶ CompositionPlan (steps, order, estimate, digest)
        │
        ▼
GovernedRuntime ──step──▶ MissionAuthority.authorize_capability()
        │                        │
        │                        ├── registry.eligible(contract, sku)
        │                        ├── revocation hook (optional)
        │                        ├── approval requirement
        │                        └── optional E62 EnforcementGate.pre_authorize()
        │
        ├── ALLOW only ──▶ CapabilityRunner.run() ──▶ real engine record
        ├── observe artifact before/after (SHA-256)
        ├── journal EXECUTED + evidence
        ├── memory.write(EPISODIC)
        └── checkpoint + supervisor
```

## Versioned interfaces

| Interface | Schema string | Where |
|---|---|---|
| Mission contract | `cain63.mission.contract.v1` (implicit dataclass) | `model.py` |
| Journal event | `cain63.journal.event.v1` (implicit) | `journal.py` |
| Capability manifest | `cain63.capability.manifest.v1` | `capabilities.py` |
| Composition plan | `cain63.composition.plan.v1` (digest over plan dict) | `composition.py` |
| Decision | `cain63.decision.v1` (dict in `Decision.to_dict`) | `governance.py` |
| Evidence bundle | `cain63.mission.evidence.bundle.v1` | `verify.py` |
| Lab report | `cain63.lab.v1` | `lab.py` |
| Benchmark | `cain63.benchmark.v1` | `benchmark.py` |
| Invariants | `cain63.invariants.v1` | `check.py` |

## Design rules that the code enforces

1. **No `DENIED` state.** A refusal is an event, not a mission state. There is no edge from a refusal to `RUNNING`.
2. **Only `ALLOW` executes.** `Decision.executable` is `outcome == "ALLOW"`, and `assert_bound` re-derives the
   operation digest. Every other outcome is non-executable by construction.
3. **The kernel re-checks before each step.** `assert_executable` reads cancellation, expiry and pending
   approvals immediately before the engine call.
4. **The runtime does not certify itself.** `verify()` transitions to `VERIFYING` and returns which criteria
   still lack evidence; `kernel.verify_criterion` is the only way to record a pass, and it refuses empty evidence.
5. **Memory cannot authorize.** The store writes `grants_authority: false`; the field is not caller-controlled.
6. **A child cannot exceed its parent.** `swarm.attenuation_ok` compares capabilities, side effects, tool calls,
   depth and resources; `delegate` refuses on any expansion.
7. **A plan is not a permission.** `CompositionEngine` marks `requires_approval` but only
   `MissionAuthority` decides, and only the runtime executes.

## Why one process

The mission journal uses SQLite with `BEGIN IMMEDIATE` around appends. That is a single-writer design. It is
honest about it: there is no distributed coordination, no leader election, and no multi-host claim. The E62/BFT
cluster is a separate system. AOS uses it for nothing yet. See `LIMITATIONS_AND_UNVERIFIED_CLAIMS.md`.

## Extending a layer

- New capability: add an engine package plus a manifest; the registry detects it.
- New execution adapter: implement `CapabilityRunner.run` and pass it in `runners=`.
- New policy: add a rule to `MissionAuthority`; do not add an LLM.
- New evidence field: add it to the journal body and to the standalone verifier, or the verifier will not
  check it. Never add a field that the verifier cannot see and call it verified.
