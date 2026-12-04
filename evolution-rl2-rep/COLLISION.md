# Space collision — read this before citing seal 1405

A concurrent session published an **RL-2D powered replication** study (`RL2D-P`, claim `C-RL2DP`,
seal **OMEGA-000001377**, bundle `rl2d-powered-replication-2026-12-01`). While preparing this
study I used the **same bundle name** and overwrote that bundle directory and its per-seal file.

What was done (2026-12-01):

1. The other session's bundle was **restored** from `artifacts/rl2p/bundle`; its own verifier
   passes and its Merkle root (`4c98f075…`) recomputes.
2. Its INDEX entry was **reconstructed** (seal 1377) from the signed bundle and the published
   claim, marked `restored: true`. The signed per-seal file is preserved as
   `SUPERSEDED-OMEGA-000001405-rl2d-name-collision.json`.
3. **OMEGA-000001405 is superseded** for this study. It was issued for a *different* record under
   the colliding name and must **not** be cited as an approval of either record.
4. This study was rebuilt under its own name, `rl2d-powered-rep2-2026-12-01`, and re-sealed.

The two records are separate and must not be merged. `RL2D-P` (1377) reports 844/1152 solved and a
PARTIAL verdict; this study (`RL2D-REP`, claim `C-RL2REP`) reports the F1/F2/F3 replication at
n=192 per family and the scope finding.
