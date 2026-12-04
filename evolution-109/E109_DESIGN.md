# E109 — Design: an open-world causal discovery organism

**Entity:** FIRME AI CORPORATION · **System:** CAIN-42 Proto-VAGI · **Branch:** `evolution-109`  
**Starting commit:** `4ad5e3e345528bad1ebab924cedf3cd0a2655ce3` (E108 sealed results)

E109 asks a different question from E107/E108. E108 learned four hidden *coordinate* rules inside one
grid-world family. E109 removes grids, coordinates and the family: a laboratory exposes variables, an
observational sample and an intervention call. The organism must decide what is causal.

## 1. Substrate

```
cain/cain2027/e109/
  types.py         typed facts: OBSERVED / DERIVED / COUNTERFACTUAL / UNVERIFIED / VERIFIED
  grammar.py       universal hypothesis grammar + BIC fit
  engine.py        active discovery: coverage, expected information value, freeze, validation
  bench.py         five matched arms, truth evaluation, paired statistics
  transfer.py      surface-free templates and four transfer directions
  memory.py        hash-chained governed causal memory, suspension and revalidation
  metacognition.py confidence, abstention, calibration
  collective.py    five roles, separate Ed25519 identities, Byzantine injection
  governance.py    loopback CAIN decision service + resource-side enforcement
  stats.py         Wilson, exact binomial/McNemar, paired bootstrap, BH, ECE
scripts/evolution109/
  worlds.py        ten independent generators (stdlib only)
  sealed_generator.py  sealed set + SHA-256 commitment (stdlib only)
  run_e109.py      campaign
  build_ledgers.py full hypothesis/experiment ledgers
  build_bundle.py  evidence package
  verify_e109_offline.py  standalone verifier (no CAIN imports)
```

The discovery engine never imports a generator. The generators never import CAIN.

## 2. Hypothesis grammar

A hypothesis is `(form, parents, params, lag, polarity)`. The forms are:

| form | meaning |
|---|---|
| `no_effect` | target independent of every observable |
| `copy(x)` | target = x |
| `threshold(x, t)` | target = 1 iff x ≥ t |
| `equality(x, v)` | target = 1 iff x = v |
| `conjunction(a, b)` | target = a ∧ b |
| `disjunction(a, b)` | target = a ∨ b |
| `xor(a, b)` | target = a ⊕ b |
| `gate(ctx, c, eff)` | target = eff iff ctx = c |
| `gate_ge(ctx, c, eff)` | target = eff iff ctx ≥ c |
| `delay(x, d)` | target at t = x at t−d |

`polarity` inverts any form. The grammar contains no variable name, coordinate, family identifier,
seed or answer. It is a hypothesis *space*: the organism must search it and confirm the survivor.

Fit: for a hypothesis, the deterministic prediction is compared with the observed target; the error
rate ε is the smoothed empirical error and the score is BIC `LL − ½ k ln n`. Posterior weights are a
softmax over BIC with a small uniform floor (`exploration_mix = 0.15`) so a rare form is not eliminated
before an experiment can distinguish it.

## 3. Active experimentation

1. Draw 40 observational records.
2. Generate and screen the grammar (bounded, form-diverse).
3. **Coverage**: one probe per identifiability kind — a single-variable probe, a joint probe for each
   pair, a context probe at a non-rest level, and (when the lab has memory) two hold lengths. Some
   mechanisms are unidentifiable without one probe of that kind; the plan never names a variable.
4. **Information value**: for every remaining candidate, compute the mutual information between the
   hypothesis and the outcome under the current posterior, divide by cost, add a 25% bonus when the
   probe is predicted to split the two leading explanations.
5. Stop when the leader is confident and at least 12 interventions have run, or at budget.
6. **Freeze** a form-diverse set (top overall plus each form's best; parameter-diverse for gates,
   thresholds and delays).
7. **Validate** on a hypothesis-independent confirmation design covering every value of every variable,
   plus random confounder cells. Two nulls: shuffled labels and shuffled structure (random parent
   substitution). Benjamini–Hochberg over the frozen set. Promotion requires label p ≤ 0.01,
   structure p ≤ 0.05, balanced accuracy ≥ 0.75 and effect ≥ 0.18.
8. Promote at most one rule per environment. Keep every hypothesis and every rejection in the ledger.

**Change detection.** A rule is fitted on the first 40% of the record. If it was accurate before a
split, inaccurate after, and a different rule is accurate after *and does not explain the earlier era*,
a change is declared. It is then confirmed on fresh interventions; otherwise it is classified
`UNCONFIRMED` and the original data are retained.

## 4. Ten families (three withheld)

| family | mechanism class | split |
|---|---|---|
| threshold | single-variable threshold with a confounder | dev |
| resource | conjunctive dependency; single interventions negative | dev |
| dependency | same relation, different implementation and joint cost | dev |
| conditional | context-gated effect (`M ≥ c`) | dev |
| state | threshold inverts at a hidden change point | dev |
| null | no reliable rule | dev |
| shuffled | deterministic structureless target | dev |
| temporal | delayed response, hidden lag | held out |
| interaction | XOR interaction; marginal effect reverses | held out |
| confounded | correlate X of cause Z; intervening on X does nothing | held out |

## 5. Matched arms

All arms share the grammar, fit, freeze policy and confirmation statistics. Only experiment selection
differs: `e109` (coverage + information value), `random`, `fixed` (declaration order),
`uncertainty` (greedy outcome entropy), `e108` (marginal-lift focus). Equal observational sample and
equal intervention budget.

## 6. Transfer

A rule becomes a template `{form, cardinality, identification}` with no variable names. Four
directions: `resource → dependency` (NEAR), `interaction → resource` (STRUCTURAL: cardinality and
joint strategy only), `temporal → state` (STRATEGY), `conditional → null` (NEGATIVE). The transfer arm
gets the template; the flat arm gets none; both get the same target budget. A transfer counts only as
an improvement in held-out target performance without the target solution.

## 7. Memory

Append-only hash chain. A rule enters as UNVERIFIED unless its validation record has `promoted: true`.
`query` is validity-scope aware and always returns `grants_authority: false`. Contradiction first
suspends, then distinguishes environment change (keep as history, rediscover), mechanism change
(revise, keep the original record) and insufficient evidence (hold for review). Any byte change to the
file is detected on load.

## 8. Metacognition, collective, governance

*Claim confidence* = posterior × confirmation accuracy × (1 − adjusted p). Below 0.55 the organism
abstains; 0.55–0.75 requests human review. Calibration is measured by ECE on sealed claims; abstention
is scored against negative-control environments.

Five collective roles have separate Ed25519 identities. The shared arm passes accumulated observations
between agents at equal total budget; the Byzantine arm injects a signed false discovery that the
reviewer must reject on fresh data.

Every governed laboratory effect in the governance test passes through a CAIN decision service and a
resource that pins the authority key, matches the exact request, refuses replays/expiry/revocation and
applies signed KILL/REVOKE orders itself. The test is **loopback, two services, one process** — not the
production MCPGate; the production path is reported BLOCKED.

## 9. Honest limits

- Constructed discrete laboratories with binary targets, not a field study.
- The grammar contains the functional forms used by the generators. A mechanism outside it is unfindable.
- The confirmation design is generous (40–120 interventions). Final discovery is therefore similar
  across arms; the measured advantage of active selection is small and is reported as PARTIAL.
- No third-party audit, no independent witness, no AGI/VAGI claim. The evidence key is self-generated.
- The exact gating level of the conditional family is often imprecise (the parent set is recovered, the
  cut is not always the promoted parameter).
