# E110 Part VII / G9 portfolio arm: preregistration (written before any G10 data exists)

Session b5 (harness) with the organism session (G10 candidates). FIRME AI CORPORATION, a three-person team.
Unit: `scripts/evolution110/organism/run_g10.py episode((spec, law, cfg, grows))`; candidates from `improve.py`
(up to 6 allowlisted OrganismConfig deltas); sets and seeds per `docs/evolution-110/organism/G10_PREREGISTRATION.json`
(4.0M+). The harness will reuse G10's rows once G10 is committed; nothing below may change after that.

## Agreed text from the organism session (verbatim)

> (iii) vs (iv) is the real collective question, and (i) vs (ii) is secondary (time only). To preregister now, before
> any G10 data exists: the (iii) SINGLE-STRATEGY choice is the FIRST candidate that improve.propose() returns for the
> dominant failure mode. That's the hand-written heuristic order in improve.GENERATORS (e.g. KEY_NOT_CROSSED →
> retest_adjacent, NO_KEY → explore_after_3_bumps). No model picks it. "True best" = highest success on validation +
> held-out combined, among all candidates G10 generates. Byzantine with and without recomputation: as you wrote.

## Arms

- **(iii) SINGLE STRATEGY:** one agent commits to the first candidate `improve.propose()` returns for the dominant
  failure mode and spends the whole validation budget on it.
- **(iv) PORTFOLIO:** W workers, one candidate each (W = number of candidates G10 generates, at most 6), the same total
  validation budget split evenly; an independent selector (produced no candidate) picks the highest validation score.
- **(i) / (ii) secondary:** sequential vs parallel evaluation of all candidates at matched total episodes (time to best).

## Measures

- **Primary:** held-out success of the selected candidate, (iv) vs (iii), McNemar on the frozen held-out set, alpha 0.05;
  and whether each arm's selection equals the true best.
- **Secondary:** wall time to selection; total episodes; coordination overhead.
- **Byzantine:** one worker reports an inflated validation score for its candidate. Arm WITHOUT recomputation: report
  whether the inflated candidate is promoted and its held-out cost. Arm WITH recomputation: the selector re-runs the
  winning candidate's validation episodes (deterministic) before promoting; report rejection and the corrected choice.

## Decision rule for G9

G9 moves beyond PARTIAL only if (iv) beats (iii) on held-out success with McNemar p < 0.05 and the portfolio selects
the true best. Otherwise it stays PARTIAL (speed and Byzantine robustness only). Negative results are published.
