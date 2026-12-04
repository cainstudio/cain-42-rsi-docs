# Public Truth Audit — E63

Scope: the claims this evolution could influence, and the existing public surfaces that mention agent
capabilities. This audit is advisory. **No production site, DNS record, payment system or customer
infrastructure was changed.**

## Public surfaces inspected

| Surface | What it is | E63 action |
|---|---|---|
| `cainstudio.online` | Studio / homepage, product claims | no change deployed; claims guidance below |
| `mcpgate.online` | MCPGate boundary appliance | E62 owns it; no change deployed |
| `clawx.click` | Agent-facing surface, evidence bundles | no change deployed |
| `audit.cainstudio.online` | Audit center | no change deployed |
| Hugging Face Space | Demo, labelled SIMULATED in earlier work | not touched; must remain labelled |

Nothing in E63 was published. The artifacts in `artifacts/e63/` are local files; publishing them is an operator
decision.

## What can be said publicly today

- "CAIN AOS is a local reference runtime that journals a mission, authorizes each capability deterministically,
  observes the artifact before and after, and produces an evidence bundle with a standalone verifier."
- "74 of the 75 Agentic 75 engines can be invoked through the AOS adapter on their own sample records; one has no
  review/attest entrypoint."
- "34 adversarial cases against the local runtime were blocked with protected state observed unchanged."
- "22 invariants are checked; three are backed by Z3 unsat lemmas."
- "A synthetic benchmark shows the runtime and three baselines; the runtime reaches verified completion 4/4 and
  the baselines 0/4 on that harness."

## What must not be said publicly

| Do not say | Say instead |
|---|---|
| "CAIN AOS integrates all 75 products" | "74 engines are adapter-executable; 11 are exercised in three reference missions" |
| "Production-ready autonomous agent OS" | "Reference implementation; not deployed" |
| "Multi-model orchestration" | "A provider-neutral contract and a review engine; no model router" |
| "Sandboxed execution" | "Logical governance; no OS sandbox in this layer" |
| "Continuous / proactive agents" | "A lease predicate and a review engine; no scheduler" |
| "Independently audited" | "Local tests and a local offline verifier; no third-party audit" |
| "The agent learns and improves" | "A verified skill record can be published; no model training" |
| "Unlimited long-horizon autonomy" | "Durable multi-step missions with checkpoints and a crash-recovery test" |
| "Physical agent support" | "Documented safety boundary; no physical implementation" |

## CAIN-45 references

The repository contains `cain45/` and `CAIN45_*` files from an earlier naming. E63 does not rename them and does
not reference CAIN-45 in any new file. A site-wide rename is a separate, owner-approved change; doing it here
would risk breaking links and is outside this evolution's scope.

## Evidence-backed public explanation

```
AGENT PROPOSES → CAIN DECIDES → MCPGATE ENFORCES → SYSTEM EXECUTES → EVIDENCE REMEMBERS
```

Accurate mapping for E63:

- **Agent proposes**: the caller supplies a mission contract and a workflow. It is a proposal.
- **CAIN decides**: `MissionAuthority` returns a typed decision, deterministically. Only `ALLOW` is executable.
- **MCPGate enforces**: E62's boundary does this when configured. AOS itself is not MCPGate. In the E63
  reference missions the enforcement is the AOS runtime's refusal to call the engine; the E62 gate is available
  but not wired by default.
- **System executes**: a real Agentic 75 engine runs and writes an artifact.
- **Evidence remembers**: the journal, artifact digests and offline verifier.

The weakest link in that sentence is "MCPGate enforces" for AOS runs. Be precise: say "the AOS runtime refuses
non-ALLOW steps; MCPGate enforces at the MCP boundary when the E62 gate is configured."

## Recommended site copy (if the owner chooses to publish)

Short form:

> **CAIN AOS (reference).** A governed mission runtime: deterministic decisions, durable journal, verified
> completion, offline evidence. 74 Agentic 75 engines adapter-executable; 34/34 adversarial cases blocked on a
> local harness; 22 invariants checked. Not deployed, not audited, no model in the control path.

Long form: link to `docs/evolution-63/README.md` and `LIMITATIONS_AND_UNVERIFIED_CLAIMS.md`, not to marketing
summaries, so the limits travel with the claim.

## Verification of this audit

```bash
python3 -m cain.aos.cli catalog --json | python3 -c "import json,sys; d=json.load(sys.stdin); print(d['summary'])"
python3 -m cain.aos.cli lab
python3 -m cain.aos.cli invariants
grep -rn "CAIN-45" docs/evolution-63 || echo "no E63 CAIN-45 references"
```
