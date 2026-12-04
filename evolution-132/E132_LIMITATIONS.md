# E132 limitations

1. **Constructed domain.** Eight authored concepts, integer chains. Not professional work, not an
   external benchmark.
2. **Curriculum assumption.** The tier-1 concept tasks are authored to cover the vocabulary. The
   system learns the concepts itself, but the *coverage* is a curriculum design choice. A real
   stream may not present every concept alone.
3. **Alphabet pinning is supervised by tier labels.** The improver uses `tier == 1` to identify
   which solved programs are single concepts. The labels describe task structure, not answers, but
   this is a form of curriculum structure the system is handed.
4. **Three generations, one seed.** A targeted mechanism experiment. No distributional claim.
5. **Budget asymmetry with a matched control.** The portfolio spends 3.44M evaluations per task;
   the `fixed` arm spends 150k; the `fixed_budget` arm spends 3.44M on the same library and the old
   frontier, which is the clean comparison. Wall-clock and energy are not measured.
6. **MITM cost.** The meet-in-the-middle fallback enumerates 3+3 halves over all depth-2 macros.
   With 27 macros that is 27⁶ pair checks in the worst case; the 3M cap means it can still miss.
   It is a fallback, not a proof of completeness.
7. **Top-8 alphabet.** If two learned concepts are function-equivalent, deduplication collapses
   them and the alphabet may have fewer than eight distinct functions. That is correct behaviour
   but changes the frontier.
8. **No model.** No weights are trained or updated; no model is in the loop.
9. **No external reviewer.** Same team wrote engine, generator and verifier. The verifier imports
   no CAIN code but is not an audit.
10. **Self-generated key.** The Ed25519 signature proves integrity after signing, not identity.
11. **No third-party audit, SOC 2, certification or hardware attestation.**
12. **Not deployed.** No production route or customer data changed.
13. **Runtime.** Minutes, not hours. No all-day soak is claimed.
14. **AGI status: NOT ACHIEVED.** No claim of general intelligence or unbounded RSI.
