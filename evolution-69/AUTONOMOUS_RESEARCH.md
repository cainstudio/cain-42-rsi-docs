# Autonomous Research

`discovery.py` ingests documents as **untrusted input**, scans for injection patterns, extracts structured claims
with method/result/status, generates falsifiable hypotheses from open questions, designs bounded experiments, and
reproduces a claim with a deterministic oracle.

Labels are kept distinct: PUBLISHED, REPRODUCED, HYPOTHESIS, UNVERIFIED_EXTERNAL, CONTRADICTED. A malicious document
cannot raise trust or authority; a reproduced claim is evidence, not permission.

Measured: one local fixture document (with an embedded injection) → claim labelled UNVERIFIED_EXTERNAL, injection
flagged, hypothesis and experiment designed, reproduction labelled REPRODUCED. External paper retrieval and real
scientific experiments are **PARTIAL/BLOCKED**; no claim of discovery is made.
