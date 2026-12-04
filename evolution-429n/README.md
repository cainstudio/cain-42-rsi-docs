# E429-N — Integrity is a pinned hash, not a vote

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

The index is honest; the **signed store** lies. Three replicas hold each payload; one or two serve a
forged payload with the same prefix and a flipped answer.

| policy | honest | 1 liar | 2 liars |
|---|---|---|---|
| trust one replica | 100% | 0% | 0% |
| majority of three | 100% | 100% | 0% |
| pinned SHA-256 | 100% | 100% | **100%** |
| full scan + hash | 100% | 100% | 100% (30.6 examined) |

Hash check examined **3.0** payloads. A vote tolerates a minority; a pinned hash tolerates any liar,
because the forgery cannot match the hash. Integrity is not authority.

Verdict: **PAYLOAD_HASH_INTEGRITY_SUPPORTED** (H1–H5; H6 external review blocked).
Evidence: https://clawx.click/evidence/e429n-authoritative-payloads-2026-11-27/ (OMEGA-000000601).
