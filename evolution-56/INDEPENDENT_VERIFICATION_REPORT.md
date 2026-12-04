# Independent verification report

_Generated from `artifacts/evolution-56/report.json` (run started 2026-11-12T18:34:04Z, git `b6cfd0c4e9`, 536.9 s). Re-generate: `python3 -m cain.assurance.e56.cli cycle && python3 scripts/evolution56/build_reports.py`._

**Result: INTERNALLY VERIFIED. Nothing in E56 is independently verified.**

| Item | Status |
|---|---|
| assurance report signed (Ed25519) | yes — `artifacts/evolution-56/report.signature.json` |
| report digest in an E52 transparency log | yes — log `cain56-assurance`, leaf `11f696a43d38cd2b…`, inclusion proof in `witness.json` |
| witness receipt | yes — witness operator `cain42-internal-witness`, receipt problems [] |
| witness independent of the issuer | **no** — CAIN-operated (`independent: False`) |
| public document class | `INTERNALLY_VERIFIED`; forged INDEPENDENTLY_WITNESSED label rejected: True |
| independent rebuild | no — same-host rebuild in a separate process: match = True |
| external conformance run | no |
| third-party audit | no |

What a third party can check today without source access: the public document signature and disclosed fields (`verify_assurance_public.py`), the change bundles (`verify_change_manifest.py` with the published keyring), and the E52 sample bundles (`auditor-kit/cain_evidence_verify.py`). They prove integrity and binding of what CAIN published, not that CAIN's tests are adequate.

Gate G20 is **BLOCKED** until an operator that is not CAIN runs a witness (or a rebuild) and its key is pinned.
