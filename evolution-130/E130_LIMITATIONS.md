# E130 limitations and failure modes

Read this before quoting any E130 number. The design is deliberately aggressive; these are the
places where it can mislead.

1. **Constructed domain.** Integer-rule induction over chains of a fixed eight-concept vocabulary.
   It is not software engineering, science, business, or an external benchmark. Success does not
   transfer automatically.
2. **Fixed vocabulary.** The concepts are authored, not discovered. The loop learns *combinations*
   and *macros*, not new primitive semantics. A genuinely new primitive is outside this experiment.
3. **Weak RSI.** The system writes executable data programs into its own library and selects among
   four compression strategies. It does not rewrite its evaluator, verifier, generator, weights or
   arbitrary source. This is open-ended library learning plus meta-selection, not a Gödel machine.
4. **No model.** No weights are trained or updated; no model is in the loop. The result is
   deterministic search and compression.
5. **Top-K search.** The library may hold 512 entries, but the engine searches only the top 64 by
   prior. A useful macro outside the top 64 is dormant. The run reports budget exhaustion and
   per-tier coverage, but the top-K cut is a real ceiling.
6. **Library bound.** 512 entries is a resource bound, not a discovered limit. If the run reaches
   it, the report says so; a larger bound was not tested.
7. **Rotating curriculum.** Each generation sees a different 72-task slice. Per-generation
   `dev_solved` is therefore **not comparable across generations**; only sealed results are.
8. **Meta-probe noise.** Strategy selection uses 24 held-out development tasks and 55k evaluations.
   That is a small sample. The selector can pick a strategy that is locally best on the probe and
   worse on the sealed set. The full four-way score table is recorded so a reviewer can see how
   close the choice was.
9. **Meta overhead.** Selection costs roughly four strategies × 24 tasks × 55k evaluations per
   generation. It is not free. The report states the overhead; a compute-matched fixed arm with the
   same extra budget was **not** run, so a compute explanation for a small meta win cannot be
   excluded by construction.
10. **Small sealed set.** 48 sealed tasks (6 per tier across 8 tiers). Per-tier fractions are
    coarse. Wilson intervals are not reported for every cell.
11. **Nominal tiers.** A tier is the number of concepts in the hidden chain, not a proof of semantic
    depth. Functional equivalences can make a task reachable one generation earlier. The gates
    reject the known cases, not every case.
12. **One main seed.** The main campaign uses one world seed. A second seed is run for direction
    replication, not as an independent replication by another team.
13. **No external reviewer.** The same team wrote the engine, generator, campaign and verifier. The
    verifier re-derives the numbers and imports no CAIN code, but it is not an audit.
14. **Self-generated evidence key.** The Ed25519 signature proves integrity after signing, not the
    identity of the signer. The fingerprint is not published out of band.
15. **No third-party audit, SOC 2, certification or hardware attestation.**
16. **Not deployed.** No production route, customer data, billing or public claim was changed.
17. **Runtime.** The measured campaign is minutes-to-an-hour, not an all-day soak. The continuous
    mode exists; whether a long run happened is stated in the report, and no multi-hour run is
    implied.
18. **Failure is a valid result.** If the meta arm does not beat the fixed arm, or sealed solves
    saturate, or the library bound is reached, the honest result is the ceiling of this substrate.
    Do not relabel a negative as a positive.
19. **AGI status: NOT ACHIEVED.** No claim of general intelligence, consciousness, autonomy or
    human-level capability is made or implied.
