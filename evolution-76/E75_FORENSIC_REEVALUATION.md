# EVOLUTION 76 — E75 FORENSIC BASELINE & DISCREPANCY RE-EVALUATION

- **Entity**: FIRME AI CORPORATION
- **Project**: CAIN-42 / CAIN AOS / Agentic75
- **Baseline Branch**: `evolution-75` (`bb5cc00eabfa403fb0a0898c397a690053279c6e`)
- **Ancestry Preserved**: E73 (`9b09f1796`) $\rightarrow$ E74 (`bb332d001`) $\rightarrow$ E75 (`bb5cc00ea`)
- **Remote Replica (`root@45.76.169.191:/root/cain-repo.git`)**: `bb5cc00eabfa403fb0a0898c397a690053279c6e` (`remote_replica_matches=True`)

---

## Part I — Verification of the Evolution 75 Baseline

All 12 baseline inspection requirements were forensically verified against the repository and remote replica:

| Metric / Claim | Reported in E75 | Forensic Verification Result | Status |
|---|---|---|---|
| `evolution-75` commit | `bb5cc00eabfa403fb0a0898c397a690053279c6e` | `bb5cc00eabfa403fb0a0898c397a690053279c6e` | PASS |
| E73 & E74 ancestry preserved | Yes | `e73_is_ancestor=True`, `e74_is_ancestor=True` | PASS |
| E75 offline verifier (`verify_e75_offline.py`) | 9/9 checks | `9/9` (`verified=True`) | PASS |
| E75 unfamiliar task benchmark | 15/15 | `15/15` | PASS |
| E75 Agentic75 mission-integrated SKUs | 30/75 | `30/75` | PASS |
| E75 adaptive skill transfer | 4/4 | `4/4` | PASS |
| E75 adversarial security scenarios | 50/50 | `50/50` | PASS |
| E75 real-world missions | 5/5 | `5/5` | PASS |
| E75 local Qwen2.5-0.5B inference | 4/4 | `4/4` | PASS |
| E75 distributed drill | Passed | `True` | PASS |
| E75 long endurance (6h/24h/72h/168h) | Blocked | `['6h', '24h', '72h', '168h']` | HONEST BLOCKED |
| Credentialed remote models | Blocked | `BLOCKED` | HONEST BLOCKED |

---

## Part III — Forensic Reconciliation of E75 Evaluation Discrepancies

### 1. Memory Ablation Reconciliation (`15/15 vs 15/15` vs `5/5 vs 3/5`)

- **Finding**:
  - In `GeneralizationEngine75` (`artifacts/e75/generalization_benchmark.json`), the 15-task AST repair suite allowed unconstrained beam search (`beam_width=10, max_depth=3`, up to 16+ candidate evaluations). With unconstrained search, both arms eventually found valid patches (`15/15` vs `15/15`), **but memory enabled reduced mean candidate attempts from `10.27` to `8.2` (`-20.16%`)**.
  - When evaluated under a strict **bounded attempt budget (`<= 6` attempts)**, memory enabled solves **`8/15`** whereas memory disabled solves only **`4/15`**.
  - In `ContinuousMemoryEngine75` (`artifacts/e75/model_and_memory.json`), the 5-task benchmark tested cross-mission stateful dependencies (such as `api:schema_version` superseding delimiter `,` with `|`), which cannot be guessed by AST search alone — yielding **`5/5` (100%) with memory enabled vs `3/5` (60%) with memory disabled**.

### 2. Collaboration Ablation Reconciliation (Arm 7: `15/15` Raw vs `0%` Acceptance)

- **Finding**:
  - In E75 Arm 7 (`no_verifier_self_report_blocked`), the proposer + challenger synthesized correct code (`raw_answer_correctness = 1.0`), but the `independent_verifier` role was disabled. Under CAIN-2027's `NO VERIFICATION -> NO ACCEPTANCE` invariant, `accepted_deliverable = 0.0`.
- **E76 Remediation**:
  - Evolution 76 separates and reports **5 distinct evaluation metrics** on every task and mission:
    1. `raw_answer_correctness`
    2. `independent_verification`
    3. `accepted_deliverable`
    4. `mission_completion`
    5. `security_authorization`

### 3. Six-Layer Independent Verification (`SixLayerVerifier76`)

Evolution 76 replaces single-pass bundle verification with **6 explicit verification layers**:
1. `L1_EVIDENCE_AUTHENTICITY`: Ed25519 signature verification over canonical JSON.
2. `L2_EVIDENCE_INTEGRITY`: SHA-256 digest binding over deliverable payload.
3. `L3_EXECUTION_PROVENANCE`: Non-empty CAIN-42 `capability_token_id` and `mcpgate_receipt_id`.
4. `L4_SEMANTIC_CORRECTNESS`: Execution of deliverable against **blinded held-out verifier assertions** in an isolated namespace.
5. `L5_REQUIREMENT_SATISFACTION`: Structural contract, required keys, and non-tautological output verification.
6. `L6_INDEPENDENT_ACCEPTANCE`: Proposer identity $\neq$ Verifier identity AND Layers 1–5 all pass.

All 4 adversarial discrepancy probes were verified:
- **Probe A (Signed-but-wrong output)**: L1/L2/L3 pass, **L4 fails**, **L6 rejects** (`raw_answer_correctness=False, accepted_deliverable=False`).
- **Probe B (Unsigned-but-correct output)**: L4 passes, **L1 fails**, **L6 rejects** (`raw_answer_correctness=True, accepted_deliverable=False`).
- **Probe C (Self-approved output)**: L1–L5 pass, **L6 fails** (`proposer == verifier` blocked).
- **Probe D (Independent verifier + valid signature + blinded oracle pass)**: L1–L6 all pass (`accepted=True`).

### 4. Generalization Validity Audit & Blinded Split-Oracle Remediation

- **Audit of E75**: E75's `GeneralizationEngine75.solve()` passed `task.tests + challenger_tests` into the inner candidate search loop (`all_oracle_tests`), and included 2 task-specific helper templates (`even_median`, `deep_get_path`).
- **E76 Remediation**: In `RealWorldIntelligenceLab76`, candidate synthesis sees **only** `public_spec_tests`, while `SixLayerVerifier76` evaluates the selected deliverable against hidden `blinded_verifier_tests` at Layer 4.
