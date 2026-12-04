# Autonomous security research

Code: `cain/assurance/e56/research.py`. Seven independent detectors over the E5x governance core and E56 itself:

| Detector | Method |
|---|---|
| static | AST rules: fail-open exception handlers, `==` on secret-looking values in verifiers, `eval/exec`, `pickle`, unsafe YAML, `shell=True`, insecure randomness, `verify=False`, `assert` as a security check |
| secrets | regexes for PEM private keys, Anthropic/OpenAI/GitHub/AWS/Stripe tokens over code and published E5x artifacts |
| probe | dynamic exploit attempts against the real modules; a finding only when the attack succeeds |
| fuzz | seeded random malformed input to `parse_request`, `verify_checkpoint`, `verify_receipt`, `verify_evidence_envelope`; acceptance of junk = CRITICAL, untyped crash = LOW |
| mutation | 6 E56 kernel mutants (federation + control plane) + the 12 E50 capability mutants |
| deps | `pip-audit` of `scripts/ci/requirements-authorization.txt` (external; a failed audit is EXTERNAL_FAILURE, never PASS) |
| regress | the E50–E55 suites |

Every finding carries: ID, component, reproduction command, severity, exploitability, evidence, remediation, verification test, status. Static finding IDs are stable across line moves.

**Triage**: `cain/assurance/e56/TRIAGE.json` holds reviewed verdicts with reasons. The reviewer is this session — not independent. A finding is never closed because a patch exists; the three confirmed probe findings have xfail(strict) tests that flip to XPASS (and fail the run) once the fix lands.

Run: `python3 -m cain.assurance.e56.cli research`, `probe NAME`, `fuzz --seed N`, `mutate`.
