# E129 limitations and failures (read before quoting any number)

1. **Constructed domain.** Integer-rule induction over chains of a fixed eight-concept vocabulary.
   It is not software engineering, science, business, or an external benchmark. Success here does
   not transfer automatically.
2. **Weak RSI.** The system writes executable *programs into a library*. It does not rewrite its
   own evaluator, its verifier, its generator, its weights, or arbitrary source code. The claim is
   self-extending policy synthesis, not a Gödel machine.
3. **No model.** No weights were trained or updated; no cloud model was called; no model was in the
   loop. The improver is deterministic enumeration plus compression.
4. **Nominal tiers.** A tier is the number of concepts in the hidden chain, not a proof of semantic
   depth. Functional equivalences let a few higher-tier tasks be solved earlier (the flat control
   reaches tier 8 on one such task). Per-tier accuracy and total solved are the honest endpoints.
5. **Saturation.** Sealed solves stopped growing after generation 2. Generation 3 added depth but
   no solves. The library hit its 96-entry bound and admitted nothing. Do not describe the curve as
   exponential or unbounded.
6. **Coverage-bound compounding.** A macro can only be learned if a development task exercises it.
   The development curriculum covers the single-concept vocabulary well and higher-order
   combinations only partially. This is the binding constraint on the result.
7. **Improvement compute is not free.** The evaluation budget is fixed across generations, which
   is what the compounding comparison holds constant. The *improver* spends extra compute
   (4-entry research search) to write macros. The claim is that the written artifact extends
   reach at fixed evaluation cost, not that total compute is lower.
8. **Compute matching is in search entries and evaluation budget, not wall-clock or energy.**
   The compute control has more entries per solve than the main arm, which is the conservative
   direction, but no joules were measured.
9. **Control-arm nuance.** The flat control matches the main arm on tiers 1–3 and reaches the same
   nominal tier 8 once. The main arm's advantage is at T4 (1.000 vs 0.375), T6 (0.125 vs 0.000) and
   total solved (35 vs 28). Both the clean comparison and the tie are published.
10. **No independent reviewer.** The same team wrote the engine, the task generator, the campaign
    and the verifier. The verifier re-derives the numbers and imports no CAIN code, but it is not
    an external audit. External reproduction is **BLOCKED** until a named outside person runs it.
11. **Self-generated evidence key.** The Ed25519 signature proves the bundle was not changed after
    signing. It does not prove who signed it. The fingerprint has not been published out of band.
12. **No third-party audit, no SOC 2, no certification, no hardware attestation.**
13. **Not deployed.** No production route, customer data, billing or public claim was changed by
    this evolution.
14. **No long run completed.** A continuous `longrun` mode exists (per-epoch bundles, kill switch,
    checkpointed evidence). A multi-hour or all-day run was **not** completed in this session. The
    measured run is 540.5 s of actual wall clock. Do not call it an eight-hour soak.
15. **One world seed.** The confirmatory run used seed 128. The protocol supports replication on a
    fresh seed; it was not run here. Treat the result as one frozen sample, not a distribution.
16. **Small sealed set.** 48 sealed tasks (8 per tier). Wilson intervals were not computed for this
    report; the per-tier fractions are coarse.
17. **The library bound is a design choice.** 96 entries is a resource bound, not a discovered
    limit. A larger bound may change the saturation point; that experiment was not run.
18. **The "emergent" set is relative to generation 0.** A task counted as emergent was unsolved by
    the frozen engine on this sealed set, not proven unsolvable in general.
19. **AGI status: NOT ACHIEVED.** No claim of general intelligence, consciousness, autonomy or
    human-level capability is made or implied.
