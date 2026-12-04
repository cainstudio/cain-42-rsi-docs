# E157 design — a constructed-microcosm test of improving the research procedure

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL.** E157 is a research layer over CAIN-42, not a new moat and not a second CAIN.

## The question

Can the organism improve the research procedure that produces its improvements, and does the change survive a fresh-salt, held-out evaluation? The experiment separates three things that are often conflated:

1. a better final answer (a descendant),
2. a better research action (the improver),
3. compounding recursive improvement (later improvers improve the mechanism that produces improvements).

E157 is designed to be able to fail at (2) and (3), and it reports the negatives.

## The domain

A task is a binary rule-identification problem with 8 binary features. The research procedure sees 120 balanced training rows and may request up to 8 candidate configurations. Each configuration is a small learner (tree, linear threshold, conjunction, parity, k-nearest neighbour, naive Bayes, or an ensemble), optionally with feature restriction or class-prior thresholding. The trusted evaluator fits the configuration and scores **balanced accuracy** on 600 held-out rows.

The hidden labels are never passed to a procedure. The procedure receives training data and development-split feedback only. The hidden tasks are generated from a 128-bit salt whose SHA-256 commitment is in the frozen preregistration.

## The improver

The object of improvement is the **proposer policy**: how the procedure chooses which edit operator to apply next. The operator library is human-designed. The organism selects, composes, tunes and validates; no model wrote accepted procedure source. This is the same limitation as E150 and is disclosed everywhere.

Policies:

| Policy | What it does |
|---|---|
| `random` (G0) | uniform operator at every step |
| `contextual` | maps a cheap training-data signature (xor / conj / linear / other) to a small operator pool, with exploration |
| `sweep` (G1) | one systematic pass over the contextual pool, then exploit the best |
| `early` (G2) | sweep with an early stop after a strong candidate |
| `failure_aware` (G3 attempt) | sweep plus a memory that only avoids strongly negative operators |
| `memory_safe` | ranks the contextual pool by a Beta memory |
| `model_prior` | a frozen Claude-generated operator ranking, with exploration |
| `transfer` | operator priors learned in a source domain, applied to a target domain |

An accepted generation becomes the next research parent only after a paired, fresh-salt, held-out comparison.

## Compute matching

Every arm receives exactly 8 candidate evaluations per trial on identical development tasks. Hidden audit cost (the submitted config and the parent on 3 hidden tasks) is charged to every arm. Fits, candidate evaluations, wall time and model calls are recorded. The research loop makes **zero model calls**.

G2's early-stop saving is a property of the treatment by construction. The measured question is whether hidden accuracy is non-inferior, not whether the saving is surprising.

## The tracks

- **B (primary):** 8 policies × 150 paired problems. Primary confirmatory test is G1 vs G0.
- **C (generations):** G0 → G1 → G2 → G3 with capability acceptance and an efficiency-only acceptance for G2.
- **D (memory):** M0–M5 × 120 problems plus poisoned runs for M2/M4/M5.
- **U (unseen):** G1 vs G0 on parity4, majority and noisy-conj, 120 problems.
- **Retention:** four generations × 180 problems across all 12 constructed families, with a preregistered −0.01 non-inferiority margin.
- **Transfer:** source-domain operator priors → three target families; controls are scratch, a random prior and the human contextual policy.
- **Collective:** three real OS worker processes with a shared file memory vs one worker with the same total budget.
- **Director:** eight allocation strategies × 60 live trials (uniform, random, greedy, UCB, information, contextual, memory, hybrid).
- **Meta:** evidence-selected vs random-selected strategy search at a three-candidate decision budget.
- **Public data:** scikit-learn bundled tabular data, five folds each, as a reproducibility check — **not** a novel discovery.
- **Durability:** SQLite queue, leases, a worker SIGKILL, a replacement worker, a kill-switch fence and a short resume. **Not** a 24/7 soak; host reboot is BLOCKED.
- **Security:** AST guard, network-isolated sandbox, memory poisoning, evidence tamper, replay, kill switch, prompt injection and claim audit.

## Statistics

The primary test is one-sided paired Student t on hidden gain, alpha 0.025 after Holm over the three guided arms. Secondary hypotheses use Holm within their family, with a Benjamini-Hochberg FDR reported across all 16 p-values. A non-significant or negative result is published. The preregistration fixes the sample sizes, thresholds and stopping rule.

## Honest boundaries

- Constructed tasks, built by the same team that wrote the evaluator.
- Human-designed operator library; no model-authored accepted source.
- One local host; no external reviewer; no third-party audit.
- Self-generated evidence key (integrity, not identity).
- No GPU and no neural weights.
- The public-data check is not a discovery.
- The research loop does not call the production MCPGate boundary; the boundary is the authority and a returned configuration is data.
- **AGI is not established; RSI remains experimental.**
