# E131 limitations

1. **Targeted experiment.** E131 runs `main`, `plan`, `fixed`, `compute` and `frozen`. It does
   **not** repeat E130's `flat` and `random` arms, so the full RSI control claim remains E130's.
   Do not present E131 as a full control suite.
2. **Constructed domain.** Integer-rule induction over eight authored concepts. Not professional
   work, not an external benchmark.
3. **Budget asymmetry.** The portfolio spends up to 440k evaluations per task; the fixed arm spends
   150k. The `compute` arm spends 440k on the old frontier, so the primary comparison controls for
   total budget, but wall-clock and energy are not measured.
4. **Concept-layer dependence.** The deep plan assumes the improver wrote the eight depth-2 concept
   macros and that the prior ranks them in the top eight. If a concept is missing or ranked out,
   the plan cannot spell the task. This is a real failure mode, recorded in the results.
5. **Top-8 choice.** The alphabet plan searches eight entries. A larger concept set would need a
   larger budget or a better ordering; neither was tested.
6. **Four generations.** The targeted run is four generations (0–3). Longer runs are E130's
   territory and may reach different ceilings.
7. **One seed.** No second world seed was run for E131.
8. **No model.** No weights are trained or updated; no model is in the loop.
9. **No external reviewer.** Same team wrote engine, generator, campaign and verifier. The verifier
   re-derives the numbers and imports no CAIN code, but it is not an audit.
10. **Self-generated key.** The Ed25519 signature proves integrity after signing, not identity.
11. **No third-party audit, SOC 2, certification or hardware attestation.**
12. **Not deployed.** No production route or customer data changed.
13. **Runtime.** Minutes, not hours. No all-day soak is claimed.
14. **AGI status: NOT ACHIEVED.** No claim of general intelligence or unbounded RSI.
