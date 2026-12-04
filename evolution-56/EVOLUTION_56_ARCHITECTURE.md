# Evolution 56 — architecture

E56 adds **no new moat**. It extends Moat 6 (Adversarial Trust Engine: research, fuzzing, mutation, twin) and Moat 7 (Autonomous Trust Control Loop: assurance cycle, recovery, rollback), and uses Moat 4 (provenance: signed manifests, E52 log) for its evidence. Code: `cain/assurance/e56/`.

```
                 ┌──────────── assurance cycle (python3 -m cain.assurance.e56.cli cycle) ────────────┐
DISCOVER ──► research.py (static, secrets, probes, fuzz, mutation, pip-audit, regression)            │
ANALYZE  ──► assurance.py (14 domains; UNKNOWN never counts as healthy)                               │
PROPOSE  ──► proposals.py (AGENT principal; patch only inside a throwaway copy)                       │
VERIFY   ──► formal.py (Z3, model checker, TLC on existing TLA+, correspondence with real code)        │
TEST     ──► twin.py (SIMULATED multi-org), regression_checks.py, policy.py                            │
APPROVE  ──► authority.py (digest-bound Ed25519 approvals, separation of duties, hash-chained ledger) │
PROVE    ──► pcc.py + scripts/evolution56/verify_change_manifest.py (standalone, no CAIN imports)      │
DEPLOY   ──► deploy.py (staging → canary → full, real local processes, automatic rollback)            │
RECOVER  ──► recovery.py (bounded playbooks, circuit breaker, signed evidence)                        │
PUBLISH  ──► attest.py (signed report, E52 log + witness, selective-disclosure public document)       │
                 └───────────────────────────────────────────────────────────────────────────────────┘
```

Trust boundary: `kernel.py` lists 11 enforcement files; their SHA-256 pins live in `KERNEL_PINS.json`. Any change touching them is KERNEL class (two human approvals, human signer ≠ proposer). The improvement engine cannot write the working tree, the pins, the authority registry or keys.

Separation that matters most: **authority state is not part of a release**. `deploy.AuthorityStore` holds credentials, revocations and the epoch outside every release directory; a release that ships an authority file is refused. Rolling code back therefore cannot restore revoked authority.

What runs where: everything in this evolution runs on the development host. No production host, live gateway, or validator cluster was modified or probed.
