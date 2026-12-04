# E422-N — Negative knowledge under poisoning

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

Four deterministic agents share one Ed25519-signed, SHA-256 hash-chained SQLite memory and run a
bounded experimental RSI test over 96 candidate 3-term DNF rules. The study isolates a property the
positive-knowledge line did not measure: **a single falsifying row is globally sound negative
knowledge**, while "passes my shard" is only local.

- **Efficiency:** 240.4 units (verified failures) vs 384.0 (four isolated agents), 37.4% less work,
  12/12 paired wins; replicated 240.5 vs 384.0.
- **Parity, not capability:** the isolated agents also identify the rule (their four disjoint
  64-row shards cover the 256-row space). The gain is coordination/efficiency.
- **Attack:** a signed false failure, trusted, suppresses the truth in 0/12 poison worlds.
- **Defence:** a one-row re-audit by a different agent keeps 12/12 and catches the witness 12/12;
  it costs 30.8% of the isolated run, so the ≤10% cost hypothesis (H4) fails.
- **Deferred repair:** admit, then reproduce with two agents: 12/12 recovery at 104 units,
  cheaper than re-audit but with a suppression window, so H5 fails as written.
- **Real processes:** 96 separate OS processes, one shared memory, 96 distinct PIDs, chain valid,
  parity with the in-process protocol.

Verdict: **PARTIAL** (H1, H2, H3, H6 supported; H4, H5 not supported; H7 external review blocked).

Evidence: https://clawx.click/evidence/e422n-negative-knowledge-2026-11-27/ (OMEGA-000000582 ALLOWED).
