# Protected security kernel

"Immutable" here means: **cannot be changed by automation, and cannot be changed by one person.** It is not cryptographically or physically immutable.

Inside the boundary (`cain/assurance/e56/kernel.py::KERNEL`): `cain/governance/protocol.py`, `cain/governance/runtime.py`, `cain/continuum/hosted_capability.py`, `cain/evidence/merkle.py`, `cain/evidence/log.py`, `cain/evidence/witness.py`, `cain/federation/core.py`, `cain/controlplane/store.py`, `cain/assurance/e56/kernel.py`, `cain/assurance/e56/authority.py`, `scripts/evolution56/verify_change_manifest.py`.

Protections and their tests (`tests/test_evolution56_governance.py`, `tests/test_evolution56_research.py`):
- SHA-256 pins in `KERNEL_PINS.json`; drift is a finding every cycle and is never auto-healed. Pins change only through `ChangeAuthority.apply_kernel_pins` with an approved, signed KERNEL change. The first pins were written by `cli kernel --genesis` (refuses when pins exist), labelled `GENESIS-BOOTSTRAP (owner review pending)`.
- `FORBIDDEN_FOR_AUTOMATION`: disable kernel, modify own authorization, remove mandatory verification, grant production deploy, modify signing keys, disable emergency revocation, convert fail-closed to fail-open. Requested by an AGENT → refused and recorded as a security event; requested by a human → refused with "requires kernel change process".
- Fail-open diff review (`fail_open_signals`): heuristic rules over removed/added lines. Used as the manifest's security_scan section; it stopped release `v3b-revocation-removed`. It is a reviewer aid, not a proof.
- Separately testable: the kernel files have their own suites (E50–E55) and the mutation campaign.

Not done: the kernel is not separately deployable as its own process or package; pins are enforced at assurance time, not at import time.
