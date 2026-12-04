# Forensic Baseline — repository state at the start of Evolution 63

## Git

| Item | Value |
|---|---|
| Branch at start | `evolution-47-48-49` |
| Starting commit | `ea8a25603756ba9a88a2953fbdcc76ffe07cac76` |
| Commit subject | `Evolution 62: MCP enforcement boundary (identity gate, single-use permits, SPIRE/OIDC/SCIM labs, bypass lab) + regenerated artifacts` |
| Working tree at start | clean after committing 675 pre-existing modified/untracked files from earlier sessions |
| E62 tests at start | 47 passed (`tests/test_e62_boundary.py`, `tests/test_e62_bypass_lab.py`) |

The working tree contained substantial uncommitted E62 work (`cain/enforcement_fabric/`, SPIRE compose
configs, lab records). It was committed before E63 began so that E63 changes are separable. No user work
was overwritten.

## What E60/E61/E62 actually contain

| Layer | Path | What it does | Reused by AOS |
|---|---|---|---|
| E60 causal authority | `cain/causal_authority/` | Authority witness, commit-time revalidation, typed decisions | Decision vocabulary; witness shape |
| E61 identity federation | `cain/identity_federation/` | Identity, ownership, delegation, revocation, verification | Contract binds agent/organization; revocation hook |
| E62 enforcement | `cain/enforcement_fabric/` | `EnforcementGate`, single-use permits, effect observers, SPIRE/OIDC/SCIM labs | Optional `e62_gate` in `MissionAuthority` |
| MCP boundary | `cain/mcp_proxy.py` | Transparent interceptor + identity gate + permit propagation | Not on the AOS path; documented boundary |

E62 is real code, not a document: `cain/enforcement_fabric/gate.py` implements a typed decision pipeline
and `permit.py` implements a single-use permit whose guard checks the operation digest and revocation
epoch. It is wired into `cain/mcp_proxy.py` behind `CAIN_MCPGATE_REQUIRE_IDENTITY=1` or
`CAIN_MCPGATE_IDENTITY_CONFIG`. It is **not** enabled by default, and that is stated in
`MCP_ENFORCEMENT_ARCHITECTURE.md` of E62 and in this evolution's limitations.

## Agentic 75 inventory

`cain_agentic_products/catalog.py` defines 75 SKUs. `cain_a75_engines/<product>/` holds the engine packages.
Measured with `cain.aos.capabilities.CapabilityRegistry.from_agentic75()`:

| Metric | Value |
|---|---|
| Catalogued SKUs | 75 |
| Engine module exists + importable | 75 |
| Executable through the AOS adapter (`runner_for(...).run()`) | **74** |
| Not executable through the adapter | 1 — `CAIN-A75-002` (`labpreflight`, no `review`/`attest` entrypoint) |
| Engine packages exposing `review(records)` | 73 |
| Engine packages exposing `attest(run)` | 1 (`longrun`) |
| Dedicated tests | `tests/test_a75_*.py` (per-SKU tests) |

Classification used in `artifacts/e63/capabilities.json`:
`IMPLEMENTED` = callable and has a dedicated test file; `IMPLEMENTED_BUT_UNVERIFIED` = callable, no test;
`SAMPLE_ARTIFACT_ENGINE` = file exists but not importable; `NOT_IMPLEMENTED` = no engine module.

All 75 declare `DELIVERABLE` in the catalog. The registry records the engine reality separately; it does
not upgrade a product because the catalog says so.

## Existing primitives that E63 did **not** re-invent

- Memory: `cain/memory.py`, `cain/microservices/aether33/`, `memory-integrity/`, `cain/argus/memory_firewall.py`.
  E63 adds a mission-scoped memory fabric with provenance and quarantine; it does not claim to replace them.
- Evidence: `keystone/family_verify.py`, `cain/enforcement_fabric/evidence.py`.
- Consensus: `cain/aos` does not call PBFT. It is single-process. PBFT notarizes elsewhere; AOS does not claim it.
- Skills: `cain_a75_engines/skillreview`, `savedworkflow` exist as review engines. E63's `SkillRegistry` is a
  governance record for reusable procedures, not a model fine-tune.

## Explicit non-findings

- There is no existing `cain/aos/` package. E63 created it.
- There is no prior mission state machine in the repository that could be reused; `CAIN42_EVOLUTION19_STATE_MACHINE.md`
  is a specification document, not an executable kernel. E63 implements one.
- There is no prior durable mission journal; `cain-mission-journal-verify` exists as a verifier binary/script
  name, but no journal with checkpoints was found on the AOS path. E63 implements one.

## Reproduction

```bash
git log -1 --format='%H %s'
python3 -m pytest tests/test_e62_boundary.py tests/test_e62_bypass_lab.py -q
python3 -m cain.aos.cli catalog --json | head
```
