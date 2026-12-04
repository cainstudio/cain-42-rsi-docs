# E438-N — The lesson must be verified, or it becomes the policy

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

Agents learn the E433-N cost-frontier policy from trials in one governed memory, at an equal total
trial budget (8 fault blocks × 60 trials).

| arm | regret | final policy accuracy |
|---|---|---|
| solo | 31,448 | 100% |
| shared | 33,932 | 100% |
| shared + verified admission | 33,932 | 100% |
| shared + poisoned lesson | 706,440 | — |

- **Parity, not speed:** at equal total trials, parallel exploration costs duplicate pulls.
- **The poison boundary:** an unverified insider claiming utility 5000 for `trust1` raises regret 21×.
- **Admission is the value:** verification keeps the record and rejects the lie.

Verdict: **POLICY_LEARNING_PARITY_WITH_POISON_BOUNDARY_SUPPORTED** (H1–H5; H6 external review blocked).
Evidence: https://clawx.click/evidence/e438n-policy-learning-2026-11-27/ (OMEGA-000000620 ALLOWED).
