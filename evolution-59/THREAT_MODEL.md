# Threat model

Attacker: the agent and anything it controls (proposals, its process, network replay, timing), forged sensor/state
messages, a peer agent, a forged revocation. Tested defenses are listed in ADVERSARIAL_TEST_REPORT.md. Trusted: CAIN
signing key, gateway key, safety-controller key, plant key, operator key, the host OS. Stated residual risks: gateway
key compromise (motion without a permit, still limited by the independent stop); plant or host compromise; safety
controller death during motion (no watchdog); simulated physics is not the world.
