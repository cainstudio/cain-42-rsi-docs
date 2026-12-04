# Causal authority graph

Code: `cain/causal_authority/graph.py`. Storage: SQLite (WAL) tables `nodes`, `edges`, `revoked`, `spend`, `used_tokens`, `resources`, `effects`, plus index tables.

Node = `{kind, body, parents, issuer}`; **id = SHA-256(canonical JSON)**; the issuer's Ed25519 signature covers the same object (domain `cain57.causal-node.v1`). Canonical JSON: sorted keys, no spaces, ASCII escaping, integral floats written as integers (so Python and JavaScript agree).

Kinds: PRINCIPAL, AGENT, TASK, DELEGATION, APPROVAL, CONTENT, ACTION, DECISION, COMMIT, EFFECT, OBSERVATION, REVOCATION, COMPENSATION.

| Edge (child → parents) | Signed by |
|---|---|
| AGENT → PRINCIPAL | the registering principal (pinned key) |
| TASK → PRINCIPAL | principal |
| DELEGATION → (PRINCIPAL or parent DELEGATION), delegate AGENT, TASK | principal (root) or the parent delegate agent |
| ACTION → DELEGATION, TASK, [depends_on…], [CONTENT…] | the delegate agent of that delegation |
| APPROVAL → ACTION, PRINCIPAL | human principal |
| DECISION → ACTION, [APPROVAL] | decision service |
| COMMIT → ACTION, DECISION ; EFFECT → COMMIT | commit boundary (same transaction as the write) |
| OBSERVATION → EFFECT | observer process |
| REVOCATION → target | target's issuer or a principal above it |

Properties: parents must already exist, so the graph is acyclic by construction; `verify_graph` re-checks ids, signatures and parent order. Shared authority: several agents may act under one task; multiple paths are allowed; spending in any subtree is charged to every ancestor delegation. Identity escape: AGENT nodes are only accepted from a pinned principal; a fresh key has no incoming delegation and holds nothing; delegation cycles (any repeat of a delegate in the chain) are refused at creation and at every verification.

Tools: `lineage(id)`, `descendants(id)`, `chain(delegation)`, `effective_authority(delegation)`, `verify_graph()`, `evidence.export_bundle`.

A graph records what CAIN decided and committed. It does not prove a real-world effect; see EFFECT_ASSURANCE_SPEC.md.
