# Digital twin (SIMULATED)

Code: `cain/assurance/e56/twin.py`.

Real components inside: three `federation.core.Node` organizations with mutual trust, `controlplane.ControlPlane` with six agents and a root delegation, the `hosted_capability` primitive, an E52 transparency log. Simulated: the network (partitions drop messages), the validator quorum (vote counting with Byzantine nodes that vote for two values), agent behaviour.

Events: honest cross-org calls; replay, forged origin key, target substitution, scope abuse, revoked trust; delegation and delegation escalation (amount, scope); capability use, adapter rewriting arguments after the decision, use after revocation; quorum rounds under partitions; forged tree heads; queue flooding.

Reproducibility: the trace keeps decisions and reasons, not nonces or timestamps; `replay(seed)` runs twice and compares the SHA-256 of the traces.

Regression corpus: `regressions.json` + `regression_checks.py`. Historical failures (revocation epoch lowering, capability replay, approval reuse, asserted-as-authenticated identity, cross-org replay after restart, unconditional `True` checks, insurance zero-evidence scoring, release carrying authority state) are executable checks run every cycle. The two open E56 probe findings are in the corpus as `KNOWN_OPEN`.

A passing twin run is never evidence of production safety.
