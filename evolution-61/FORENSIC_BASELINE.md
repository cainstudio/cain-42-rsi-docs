# E61 Forensic Baseline

**Starting commit:** `043028657ea708829881bd341b3a47b40653d859`
**Branch:** `evolution-47-48-49`
**Working tree at start:** 122 modified files and 382 untracked files (largely generated artifacts and
previous campaign output). User work was preserved; E61 adds new files and only makes one additive,
backward-compatible change to E60 (`identity_binding`).

## Existing components inspected

| Component | Path | Classification | Evidence |
|---|---|---|---|
| E60 Authority Witness | `cain/causal_authority/witness.py` | IMPLEMENTED_AND_TESTED | `tests/test_evolution60_commit.py` 11 passed, 3 skipped |
| E60 commit adapters | `cain/causal_authority/commit_adapters.py` | IMPLEMENTED_AND_TESTED | SQLite/Git/PostgreSQL tests |
| E60 commit route | `platform-gateway/routers/commit_governance.py` | IMPLEMENTED_NOT_INDEPENDENTLY_VERIFIED | route exists; no E61 change |
| SPIFFE-style software SVID | `platform-gateway/cain_agent_identity.py` | PARTIALLY_IMPLEMENTED | Ed25519 statement, not X.509/JWT-SVID or SPIRE |
| Identity engine (SQLite) | `cain/substrate/identity_engine.py` | IMPLEMENTED_NOT_TESTED_BY_E61 | separate legacy engine; not used as the E61 trust root |
| Runtime identity | `cain/govruntime/identity.py` | IMPLEMENTED_AND_TESTED | software measurement; explicitly not hardware attestation |
| Crypto identity/DID | `cain/cain_crypto_identity.py` | IMPLEMENTED_NOT_FULLY_REVERIFIED | DID records, permits, ledger |
| Capability/JIT tokens | `cain/execution_chain/capability.py`, `cain/jit_capability.py` | IMPLEMENTED | not replaced by E61 |
| MCP boundary | `cain/mcp_proxy.py` | IMPLEMENTED_AND_TESTED | E61 adds a separate identity gate; not wired into the production proxy route |
| Formal tools | `z3` 5.1.0 present; no TLA+/SPIRE binaries | PARTIAL | Z3 used; TLA+ not run |
| Public sites / HF | `platform-gateway/frontend`, `integrations/huggingface-space` | LIVE | no E61 public claim added |

## Commands actually run

```bash
python3 -m pytest tests/test_evolution60_commit.py -q
# 11 passed, 3 skipped
python3 -m pytest tests/test_e61_*.py -q
# 35 passed
python3 -m cain.identity_federation.cli lab
# 30/30 blocked, 4 benign, 0 false denials
```

## What the baseline does not contain

- No live SPIFFE/SPIRE deployment (`spire-agent`/`spire-server` absent).
- No external OIDC/OAuth identity provider.
- No SCIM endpoint.
- No hardware attestation quote.
- No third-party audit or certification.
- No evidence that any external organization has federated with CAIN.

These absences are recorded as BLOCKED/NOT_IMPLEMENTED in `ACCEPTANCE_GATES.md`, not papered over.
