# Federation (physical assets)

Not extended in E59. Cross-organization trust is E55 (`cain/federation/`): a trusted organization never gains
authority over another organization's asset; trust is explicit and revocable. While testing E59 a real E55 defect was
found:

**F59-01 (FIXED 2026-11-13, KERNEL, single owner approval; the 2-human ChangeAuthority quorum was not exercised).** `cain/federation/core.py` `FederationStore.consume()` pruned
expired nonces by the wall clock while `authorize_cross_org()` validates against the caller's `now`. With a validation
clock behind the wall clock by more than the grant TTL (60 s), any unrelated consume deleted the nonce and the same
single-use cross-organization grant was accepted again (reproduced deterministically; it is also why
`tests/test_evolution55_multiprocess.py::test_cross_process_cross_org_grant_has_exactly_one_winner` failed in 2 of 4
full-suite runs). Default callers (`now=None`) are not affected. Fix (prune only below min(validation clock, wall
clock) − 300 s) applied 2026-11-13 from
`artifacts/evolution-59/proposed-kernel-fixes/federation-nonce-prune-clock.patch` (kept as the record of the change);
the kernel pin for that one file was updated with the approval label, and the regression test now runs as a normal
test (strict-xfail marker removed).
