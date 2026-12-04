# E78-L — Last-Mile Evidence Closure

This directory documents the E78-L line of work: closing the E77 gaps that can be closed on
this host without inventing evidence.

## Documents

- [`FINAL_REPORT.md`](FINAL_REPORT.md) — measured results, the A-grade refusal, and blockers.
- [`SCORECARD.md`](SCORECARD.md) — 13 dimensions, 17-criterion release gate.
- [`LIMITATIONS.md`](LIMITATIONS.md) — what is still blocked or unverified.
- [`REPRODUCTION.md`](REPRODUCTION.md) — commands.
- [`ACCEPTANCE_LOG.md`](ACCEPTANCE_LOG.md) — test and verifier results.

## Code

- `cain/cain2027/e78_lastmile/` — anchor, cloud mission, cross-host mission, evidence, Rekor.
- `scripts/evolution78_lastmile/` — one-hour campaign, build, standalone verifier.
- `tests/test_cain2027_e78_lastmile.py` — 10 tests.

## One line

Real cross-host execution, replay refusal, an induced partition, a real one-hour campaign,
a pinned trust anchor and a public Rekor entry are measured. The grade is **C+ (6.92)**,
not A, because audit, funded cloud inference, deployment and multi-day wall clock are absent.
