# Reference Missions

Implementation: `cain/aos/reference_missions67.py`. Evidence: `artifacts/e67/demo-mission/evidence`,
`artifacts/e67/benchmark.json`.

All three run in real worker OS processes, produce artifacts, are independently checked, and export a v4 bundle
that verifies offline.

## 1. Repository analysis

- Worker: `analyst-1`, operation `scan_text` on fixture source.
- Findings: TODO, `eval(`, `password =` with line numbers.
- Independent check: parent recomputes findings and compares canonical digests.
- Deliverable: `repo-analysis.json`.

## 2. Data analysis

- Worker: `analyst-1`, operation `summarize_csv` on fixture CSV.
- Output: row count, columns, min/max/mean for score and hours.
- Independent check: parent recomputes the statistics.
- Deliverable: `data-analysis.json`.

## 3. Code fix with reference tests

- Worker: `engineer-1`, operation `write_artifact` returns the fixed module.
- Fix: `add` returns `a + b`; `eval` replaced with `str`.
- Independent check: parent runs a reference test file the worker did not write.
- Deliverables: `fixed_module.py`, `code-fix.json`, diff report.

## What this proves

The control path (grant → dispatch → allowlisted operation → artifact → independent check → evidence) works on
real work. It does **not** prove LLM reasoning: there is no model call. The work is deterministic tools.

## Reproduce

```bash
python3 - <<'PY'
from cain.aos.reference_missions67 import run_all
r = run_all(); print(r["all_completed"], r["all_verified"])
PY
python3 scripts/evolution67/verify_e67_offline.py artifacts/e67/demo-mission/evidence
```
