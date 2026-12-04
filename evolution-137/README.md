# E137 — Branching Recursive Intelligence Frontier

Status: **LOCAL / PARTIAL / UNSIGNED** · AGI **NOT ESTABLISHED** · RSI **EXPERIMENTAL**

E137 extends the E136 frozen task world into an explicit branching ancestry DAG:
3 G1 branches and 6 G2 children, each with parent, strategy, library digest, sealed
score, resource ledger, rollback reference and safety flags.

The canonical campaign is `cain/cain2027/e137/branching.py`. It imports a frozen copy
of the E136 core under `cain/cain2027/e137/frozen_e136/`, so E137 remains runnable if
the other session continues editing E136.

Measured (30 sealed tasks: tiers 1,2,4,6,8):

| Candidate | Solved | Tier 8 |
|---|---:|---:|
| G0 frozen | 11/30 | 0/6 |
| Best G2 (G2-C1) | 29/30 | 5/6 |
| One-step fixed control | 23/30 | 3/6 |
| Random modification | 14/30 | 0/6 |
| Flat control | 23/30 | 3/6 |

Cross-domain probe: destination tiers 6+8 **11/12** vs frozen **0/12**. This is
within one constructed generator family, not unrelated domains.

Honest limits: all three G2 branches converge to 29/30, so branch diversity is not
established; no multi-generation linear control was run; tier 12 is 0/6 and tier 16
is BLOCKED (absent from the saved E136 sealed evaluation); the public bundle is an
unsigned SHA-256 integrity manifest; same team wrote engine and verifier; no external
reviewer; no model weights were changed.

Evidence: `clawx-site/evidence/e137-branching-rsi-2026-11-21/`
Verifier: `python3 clawx-site/evidence/e137-branching-rsi-2026-11-21/verify_e137_offline.py` (18/18).
