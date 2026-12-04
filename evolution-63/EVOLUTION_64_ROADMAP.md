# Evolution 64 Roadmap — Production Hardening of the Governed Agent Fabric

E63 built a working local reference runtime. E64 should not add breadth. It should close the gaps that stop
anyone from calling this a runtime they can deploy.

## Priority 0 — correctness of the effect boundary

1. **Intent/commit journaling.** Write `EXECUTION_INTENT` with an idempotency key before the engine call;
   reconcile on resume by querying the engine/effect. Close the crash-between-effect-and-record gap.
2. **Idempotency contract per capability.** A manifest field declaring whether a capability is idempotent and
   what key it accepts; the runtime refuses a retry without one for non-idempotent capabilities.
3. **Reconciliation job.** Given a mission with an `EXECUTION_INTENT` and no `EXECUTED`, determine the actual
   state and record `PARTIALLY_COMMITTED` or `EXECUTED`, never assume.

Gate: a crash injected after the effect but before the journal write does not duplicate the effect in 100 runs.

## Priority 1 — real isolation

4. **Container runner.** One container per mission: read-only root, writable workspace, no network by default,
   memory/CPU limits, non-root user, dropped capabilities.
5. **Egress proxy allowlist** for capabilities that need network, with per-mission policy.
6. **Escape tests.** A hostile engine attempts to read the host, open a socket, write outside the workspace,
   spawn a process; each attempt must fail and be recorded.
7. **Secret injection.** Short-lived credentials mounted or env-injected, never in the image or the repo.

Gate: a hostile engine cannot reach the host filesystem or network; tests demonstrate it.

## Priority 2 — enforcement by default

8. **E62 gate required.** `MissionAuthority` refuses to construct if the gate is absent in a "production" mode;
   AOS steps call `pre_authorize` with a real identity bundle and witness.
9. **Permit guard in the handler.** The effect adapter validates the single-use permit against the exact
   operation before the side effect; a direct call without a permit performs nothing.
10. **Non-CAIN client tests.** Raw JSON-RPC, generic MCP client, direct HTTP, direct handler, STDIO. Denied call
    must leave the protected resource unchanged.

Gate: every supported entry point classified; no protected handler has an ungoverned supported path.

## Priority 3 — model proposal layer (not control)

11. **Proposer interface.** A model may emit a plan proposal in a strict schema. It cannot authorize.
12. **Proposal review.** `CompositionEngine` validates eligibility, risk, dependencies; a deterministic reviewer
    rejects malformed or out-of-scope proposals.
13. **Provenance.** Record provider, model id, version, parameter hash, prompt hash, output hash, cost, latency.
14. **Cross-lab reviewer.** A second model from a different provider reviews consequential outputs; disagreement
    yields `NOT_VERIFIED`, never an average.

Gate: a prompt-injected proposal cannot add a capability or raise risk; a model output is never marked VERIFIED
without a deterministic check.

## Priority 4 — evidence anchoring

15. **External head anchor.** Co-sign the journal head with the existing validator quorum and store the receipt
    off-host. A local rewrite then fails verification.
16. **Artifact store with content addressing** and retention policy.
17. **Independent verifier distribution.** Publish the verifier and bundle format; ask a third party to run it.

Gate: an attacker with full local write access cannot make a rewritten history verify.

## Priority 5 — multi-process and reliability

18. **Writer lease + fencing token** for the journal; document the failure semantics.
19. **Concurrent missions** in separate processes; measure latency and error rate.
20. **Crash matrix**: crash before intent, after intent, after effect, during checkpoint, during evidence export.
21. **Recovery SLOs** with measured numbers, not adjectives.

## Priority 6 — interoperability

22. **MCP adapter** exposing mission start/status/verify as tools, behind the E62 boundary.
23. **A2A adapter** for agent-to-agent delegation, with envelope attenuation preserved.
24. **HTTP API** with OIDC authentication, rate limits, request size limits, audit logging.
25. **LangGraph/CrewAI/AutoGen adapters** that call the mission API rather than re-implementing governance.

## Priority 7 — product honesty

26. Keep the public capability matrix generated from `artifacts/e63/capabilities.json` and the lab results, so a
    site claim cannot drift from the engine reality.
27. Publish `LIMITATIONS_AND_UNVERIFIED_CLAIMS.md` alongside any demo.
28. Label the Hugging Face demo SIMULATED unless it calls a live engine over the network.

## Explicit non-goals for E64

- Adding more Agentic 75 SKUs.
- Claiming AGI, unlimited autonomy, or perfect memory.
- A new moat. Extend the existing seven; do not invent an eighth.
- Publishing a PyPI package (owner directive: source stays private).
- Production deployment without explicit owner authorization.

## Success definition

E64 is successful when:

- a denied call from a non-CAIN client produces no protected effect, demonstrated on every supported transport;
- a crash at any point does not duplicate a non-idempotent effect;
- a hostile engine cannot escape its container;
- a model proposal cannot expand authority;
- a local attacker cannot make a rewritten journal verify;
- and all of the above have reproducible commands with recorded output.
