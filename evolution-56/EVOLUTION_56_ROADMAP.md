# Evolution 56 — roadmap (ordered by risk reduced per unit of work)

1. **Owner decision on the two KERNEL proposals** (`artifacts/evolution-56/proposals.json`): strict schema/protocol versions in `parse_request`; revocation + parent-chain checks in `check_delegation`. Both were verified in isolation. Applying them needs two human approvals; the xfail(strict) tests then flip and must be un-marked.
2. **Owner genesis**: register the owner's real Ed25519 keys with `ChangeAuthority.genesis` (two humans with GRANT) and re-approve the bootstrap kernel pins through a KERNEL change.
3. **CI**: add `tests/test_evolution5*` and `tests/test_evolution56_*` to `authorization-regression-gate`; run `cli cycle --quick` on pull requests touching `cain/`.
4. **Dependency pins**: upgrade cryptography, starlette, certifi, pytest, requests in `scripts/ci/requirements-authorization.txt` (SECURITY-class change).
5. **Typed refusals** in `verify_checkpoint`, `verify_receipt`, `verify_evidence_envelope` for non-object input.
6. **Independent witness / rebuild**: one operator outside CAIN runs `cain.evidence.witness` and a rebuild of the open-core archive; pin its key. This is what unblocks G20.
7. **Install and run the real frameworks** (LangGraph, CrewAI, AutoGen, OpenAI Agents SDK) in a pinned venv so the compatibility matrix can move from SHAPE_ONLY to TESTED_PASS.
8. **Bound the TLC models** (`CAINTrustInvariants` does not terminate in 75 s) or add a state constraint; add `.cfg` files for the two specs that have none.
9. **Merge the two evolution-approval models** (E56 `ChangeAuthority` for code, `EvolutionGate` for skills) behind one authority ledger.
10. Point the deployment engine at the real blue/green gateway (`rolling_deploy.py`) — only with explicit owner authorization.
