# E133 limitations

1. **Constructed domain.** Eight authored concepts, integer chains. Not professional work, not an
   external benchmark.
2. **Alphabet pinning uses curriculum structure.** The tier-1 tasks identify which solved programs
   are single concepts. The concepts are learned from examples, but the *coverage* and the label
   are curriculum design.
3. **The 4+4 join is exponential.** 8⁴ × 8⁴ = 16.7M pairs. It works for eight symbols; it does not
   scale to a larger alphabet without a different algorithm. Tier 12 (6+6) is 68B pairs and is
   **not** attempted.
4. **Nominal budget matching.** The `fixed_budget` and `compute` arms receive the same 20.74M
   budget, but the fixed frontier exhausts its ~262k candidate space and cannot spend the rest.
   The portfolio can spend it on a different algorithm. The claim is **algorithmic reach at matched
   nominal budget**, not equal wall-clock or energy. Wall-clock and joules were not measured.
5. **Three generations, one main seed.** A separate replication seed is run for direction only; it
   is not an independent reviewer and not a distributional claim.
6. **Tier 12/16 remain unsolved.** They are the next ceiling and are not claimed.
7. **The MITM is capped.** The 20M pair cap can miss a solution if the first match is late in the
   fixed enumeration. A failure is reported as budget exhaustion.
8. **No model.** No weights are trained or updated; no model is in the loop.
9. **No external reviewer.** Same team wrote engine, generator, campaign and verifier. The verifier
   imports no CAIN code but is not an audit.
10. **Self-generated key.** The Ed25519 signature proves integrity after signing, not identity.
11. **No third-party audit, SOC 2, certification or hardware attestation.**
12. **Not deployed.** No production route or customer data changed.
13. **Runtime.** Minutes, not hours. No all-day soak is claimed.
14. **AGI status: NOT ACHIEVED.** No claim of general intelligence or unbounded RSI.
