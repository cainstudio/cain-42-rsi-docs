# Evolution 68 — Hugging Face Space: workforce experience

The CAIN-42 Space (`integrations/huggingface-space/`, static SDK) now ships the workforce experience:

- **`/workforce.html`** — the governed workforce page: 1,000-worker measurements, field distribution, governance
  outcomes, missions, the evidence explanation, the run-it-yourself commands, provider/AETHER/Agentic-75 sections
  and the exact limitations.
- **`/workforce-space.js`** — loads the live ClawX public API if available, otherwise the bundled projection; renders
  benchmarks and missions.
- **In-browser evidence verification** — checks the Ed25519 manifest signature with WebCrypto and every SHA-256 file
  and artifact digest, plus the event chain and producer/verifier independence. No upload; no Python needed.
- **`/workforce-evidence/demo-100/`** — a real signed `cain68.mission.evidence.bundle.v5`: 100 worker processes,
  10 fields, 100 work tasks, 200 independently verified tasks, 100/100 cross-field verifications.
- **`/workforce-evidence/verify_e68_offline.py`** — the standalone Python verifier.
- **`/workforce-evidence/benchmarks.json`** — 100/250/500/1,000 real worker measurements.
- **`/workforce-evidence/overview.json`** — a durable-store projection (missions, agents, tasks, decisions, memory).
- **`/workforce-evidence/README.md`** — how to verify and what the trust assumption is.

Rebuild the Space assets from the repository:

```bash
python3 scripts/evolution68/export_hf_space.py
```

## What the Space can and cannot do

The Space is `sdk: static`: it cannot run 1,000 processes. It is the **evidence and explanation** surface. The
repository contains the runnable fabric (`cain_workforce/`, `scripts/evolution68/`). The hosted ClawX API is the
live read model when configured. Engineers can download the bundle and verifier and re-check them offline.

## Honesty rules shown on the page

- 0 real provider calls; live provider execution BLOCKED without credentials.
- 1,000 real workers measured; 5,000 BLOCKED by memory.
- 1,000/10,000 worker-hours are targets unless a run record says otherwise; no virtual clock.
- Host reboot recovery, independent off-host anchoring and third-party audit are not claimed.
- A local bundle is not externally anchored; pin the authority key out of band.

## Deployment

No Space deployment was performed in this evolution. The files are ready; pushing the Space is a separate,
owner-approved action.
