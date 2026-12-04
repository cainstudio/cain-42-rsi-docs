# Public assurance API (`cain56.assurance.public.v1`)

Schema: `artifacts/evolution-56/public/assurance-status.schema.json` (JSON Schema 2020-12). Reference implementation: `cain/assurance/e56/attest.py` (`public_document`, `verify_public`). Standalone verifier: `scripts/evolution56/verify_assurance_public.py` (no CAIN imports).

Document fields: `schema`, `subject` {implementation, release}, `fields`, `issuer` {operator, pub}, `signature`, `grants_authority` (always false), `identity_credential` (always false), `verification_class` (INTERNALLY_VERIFIED | SELF_REPORTED | INDEPENDENTLY_WITNESSED), `witnesses`.

Fields available: assurance_status, gates, formal_summary, findings_by_severity, open_findings, compatibility, release_manifest_verdict, simulation_label, limitations, revocation_info, build_provenance.

Selective disclosure: each field is either `{"value": …}` or `{"commitment": sha256(salt ‖ canonical(value))}`. The signature covers the commitments; the holder can reveal a withheld field later with its salt. Open findings are withheld by default (counts by severity are disclosed) so exploitable details are not published.

Safety properties enforced by the verifier: unknown top-level fields rejected; any document claiming authority or identity rejected; `INDEPENDENTLY_WITNESSED` rejected when every witness is CAIN-operated or the issuer is a witness; issuer key must be pinned by the verifier.

```
python3 scripts/evolution56/verify_assurance_public.py artifacts/evolution-56/public/assurance-status.json \
    --pub artifacts/evolution-56/public/ISSUER_PUB.txt
```

Not done: no HTTP route is mounted on the gateway (that needs the shared `main.py` router block and a deploy, both owner decisions). The documents are files in this repository.
